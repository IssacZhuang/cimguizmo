# cimguizmo Multi-Platform Build Workflow Design

## Context

cimguizmo is a C API wrapper around ImGuizmo, consumed by the Alco game engine via P/Invoke (`Alco.ImGUI`). The repo currently has no build system or CI/CD. This design adds a CMake-based build and GitHub Actions workflow to produce shared libraries for 8 platforms, mirroring the pattern already established in the cimgui repo.

## Decisions

- **Approach**: Independent workflow in cimguizmo repo (not extending cimgui's workflow)
- **cimgui dependency**: Added as git submodule
- **ImGuizmo pin**: Keep current submodule at `b10e917` (proven compatible with cimgui 1.91.6 in Alco)
- **Branch**: `b10e917-Alco` (branch name uses ImGuizmo commit SHA since cimguizmo has no version number)
- **Trigger**: Manual `workflow_dispatch` with `release_tag` input
- **Platforms**: 8 targets matching cimgui's multibuild

## Repo Structure Changes

```
cimguizmo/
  cimgui/              # NEW submodule → IssacZhuang/cimgui (1.91.6-Alco branch)
    imgui/             # cimgui's submodule (Dear ImGui, recursive init required)
  ImGuizmo/            # EXISTING submodule, pinned at b10e917
  cimguizmo.h
  cimguizmo.cpp
  generator/
  CMakeLists.txt       # NEW
  .github/
    workflows/
      build.yml        # NEW
```

## CMakeLists.txt

Two-phase build via `add_subdirectory(cimgui)`:

### Phase 1 — cimgui shared library
Built by cimgui's existing CMakeLists.txt (unmodified). Produces `cimgui.dll`/`cimgui.so`/`cimgui.dylib` with correct export macros.

### Phase 2 — cimguizmo shared library

New root CMakeLists.txt compiles:
- `cimguizmo.cpp` (generated C wrapper)
- `ImGuizmo/ImGuizmo.cpp` (upstream C++ source)

Links against the cimgui shared library from Phase 1.

Key CMake settings:
- `CIMGUIZMO_STATIC` cache option (default OFF = shared)
- `CMAKE_BUILD_TYPE=Release` only
- `-fno-exceptions -fno-rtti` on GCC/Clang (matching cimgui)
- Windows: `__declspec(dllexport)` for exports, link `cimgui` + `imm32`
- Install rule copies shared library to build output

Include paths needed:
- `${CMAKE_CURRENT_SOURCE_DIR}` (for cimguizmo.h)
- `${CMAKE_CURRENT_SOURCE_DIR}/ImGuizmo` (for ImGuizmo.h)
- cimgui provides its own include dirs via `target_include_directories`

## GitHub Actions Workflow

**File**: `.github/workflows/build.yml`
**Trigger**: `workflow_dispatch` with `release_tag` string input (e.g. `v1.91.3-alco.1`)

### Checkout requirement

`submodules: recursive` is critical — cimgui contains its own imgui submodule that must also be initialized.

### Build Matrix

Three jobs on three runners, eight targets total:

#### Job 1: `build-windows` (runner: `windows-latest`)
| Target | Toolchain | CMake flags |
|--------|-----------|-------------|
| win-x64 | MSVC x64 | `-A x64` |
| win-arm64 | MSVC ARM64 | `-A ARM64` |

#### Job 2: `build-linux` (runner: `ubuntu-latest`)
| Target | Toolchain | CMake flags |
|--------|-----------|-------------|
| linux-x64 | GCC native | default |
| linux-arm64 | GCC aarch64 cross-compile | toolchain file: `aarch64-linux-gnu-gcc` |
| android-arm64 | Android NDK arm64-v8a | NDK toolchain, `ANDROID_ABI=arm64-v8a`, min sdk 21 |
| android-x64 | Android NDK x86_64 | NDK toolchain, `ANDROID_ABI=x86_64`, min sdk 21 |

#### Job 3: `build-macos` (runner: `macos-latest`)
| Target | Toolchain | CMake flags |
|--------|-----------|-------------|
| osx-arm64 | Clang native | default |
| osx-x64 | Clang cross-compile | `-DCMAKE_OSX_ARCHITECTURES=x86_64` |

### Per-target build steps
1. Checkout with `submodules: recursive`
2. CMake configure (Release, shared library)
3. CMake build
4. Upload artifact (e.g. `cimguizmo-win-x64`)

### Release job (runs after all build jobs)
1. Download all 8 artifacts
2. Organize into NuGet runtime layout:
   ```
   runtimes/
     win-x64/native/cimguizmo.dll
     win-arm64/native/cimguizmo.dll
     linux-x64/native/cimguizmo.so
     linux-arm64/native/cimguizmo.so
     osx-arm64/native/cimguizmo.dylib
     osx-x64/native/cimguizmo.dylib
     android-arm64/native/cimguizmo.so
     android-x64/native/cimguizmo.so
   ```
3. Zip `runtimes/` directory
4. Create GitHub Release with user-provided tag
5. Upload zip as `cimguizmo-b10e917-alco-runtimes.zip`

## Cross-compilation details

- **Windows ARM64**: MSVC toolchain switch via `-A ARM64`. cimgui's CMakeLists.txt already handles `__declspec(dllexport)` and `imm32` linking.
- **Linux ARM64**: Requires `apt-get install gcc-aarch64-linux-gnu g++-aarch64-linux-gnu` and a CMake toolchain file setting `CMAKE_C_COMPILER=aarch64-linux-gnu-gcc`.
- **Android**: Uses `$ANDROID_NDK_HOME/build/cmake/android.toolchain.cmake` with `ANDROID_ABI` and `ANDROID_PLATFORM=android-21`.
- **macOS x64**: Cross-compiled on the ARM64 runner via `CMAKE_OSX_ARCHITECTURES=x86_64`.

## Verification plan

After implementation:
1. Push branch `b10e917-Alco` to origin
2. Run `gh workflow run build.yml -f release_tag=v1.91.3-alco.1 -R IssacZhuang/cimguizmo`
3. Watch with `gh run watch`
4. Confirm all 8 targets build successfully
5. Confirm GitHub Release created with correct zip containing all 8 binaries in NuGet layout
6. Copy `runtimes/` into Alco's `Src/Alco.ImGUI/` to verify integration
