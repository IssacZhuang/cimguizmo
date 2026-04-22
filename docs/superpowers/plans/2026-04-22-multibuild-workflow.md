# cimguizmo Multi-Platform Build Workflow Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a CMake build system and GitHub Actions workflow to produce cimguizmo shared libraries for 8 platforms, matching the pattern in the cimgui repo.

**Architecture:** cimgui is added as a git submodule. The root CMakeLists.txt uses `add_subdirectory(cimgui)` to build cimgui first, then compiles cimguizmo.cpp + ImGuizmo.cpp linking against cimgui. A single GitHub Actions workflow with 3 runners (windows/linux/macos) builds all 8 targets and publishes a release zip.

**Tech Stack:** CMake 3.15+, GCC/Clang/MSVC, GitHub Actions, Android NDK r26d

---

## File Structure

| File | Action | Purpose |
|------|--------|---------|
| `CMakeLists.txt` | Create | Root build: cimguizmo shared library, delegates to cimgui via add_subdirectory |
| `cimgui/` | Create (submodule) | git submodule pointing to IssacZhuang/cimgui 1.91.6-Alco branch |
| `.github/workflows/build.yml` | Create | Multi-platform CI workflow |

---

### Task 1: Create the `b10e917-Alco` branch

**Files:**
- None (git branch operation)

- [ ] **Step 1: Create branch from current master**

```bash
cd C:/Projects/cimguizmo
git checkout -b b10e917-Alco
```

- [ ] **Step 2: Verify branch**

Run: `git branch --show-current`
Expected: `b10e917-Alco`

- [ ] **Step 3: Commit (placeholder — no file changes yet, branch exists)**

No commit needed. Branch is created.

---

### Task 2: Add cimgui as a git submodule

**Files:**
- Modify: `.gitmodules`
- Create: `cimgui/` (submodule directory)

- [ ] **Step 1: Add the submodule**

```bash
cd C:/Projects/cimguizmo
git submodule add -b 1.91.6-Alco git@github.com:IssacZhuang/cimgui.git cimgui
```

- [ ] **Step 2: Initialize cimgui's own imgui submodule recursively**

```bash
cd C:/Projects/cimguizmo
git submodule update --init --recursive
```

- [ ] **Step 3: Verify submodule structure**

Run: `ls cimgui/imgui/imgui.h`
Expected: file exists

Run: `ls cimgui/cimgui.h`
Expected: file exists

Run: `git submodule status`
Expected: two submodules listed — `ImGuizmo` (pinned at `b10e917`) and `cimgui` (pinned at 1.91.6-Alco HEAD)

- [ ] **Step 4: Commit**

```bash
git add .gitmodules cimgui
git commit -m "add cimgui as git submodule (1.91.6-Alco branch)"
```

---

### Task 3: Create CMakeLists.txt

**Files:**
- Create: `CMakeLists.txt`

This is the core build file. It builds cimguizmo as a shared library by first building cimgui via `add_subdirectory`, then compiling cimguizmo.cpp + ImGuizmo.cpp and linking against cimgui.

**Include path resolution:**
- `cimguizmo.cpp` includes `"imgui.h"` → resolved by cimgui's `target_include_directories` which adds `cimgui/imgui/`
- `cimguizmo.cpp` includes `"./ImGuizmo/ImGuizmo.h"` → resolved by adding repo root to include dirs
- `cimguizmo.h` includes `"cimgui.h"` → resolved by adding `cimgui/` to include dirs
- `CIMGUI_API` is defined in `cimgui.h` (no separate definition needed)

- [ ] **Step 1: Create CMakeLists.txt**

```cmake
cmake_minimum_required(VERSION 3.15)
cmake_policy(SET CMP0091 NEW)
project(cimguizmo)

set(CMAKE_CXX_STANDARD 11)

# Phase 1: Build cimgui shared library (provides headers + link target)
set(IMGUI_STATIC "no" CACHE STRING "Build cimgui as static" FORCE)
add_subdirectory(cimgui)

# Phase 2: Build cimguizmo shared library
set(CIMGUIZMO_STATIC "no" CACHE STRING "Build as a static library")

file(GLOB CIMGUIZMO_SOURCES
    cimguizmo.cpp
    ImGuizmo/ImGuizmo.cpp
)

if(CIMGUIZMO_STATIC)
    add_library(cimguizmo STATIC ${CIMGUIZMO_SOURCES})
else()
    add_library(cimguizmo SHARED ${CIMGUIZMO_SOURCES})
endif()

target_compile_definitions(cimguizmo PUBLIC IMGUI_DISABLE_OBSOLETE_FUNCTIONS=1)

if(NOT MSVC)
    target_compile_options(cimguizmo PRIVATE -fno-exceptions -fno-rtti)
endif()

if(WIN32)
    target_compile_definitions(cimguizmo PUBLIC IMGUI_IMPL_API=extern\t"C"\t__declspec\(dllexport\))
endif()

# Include paths
target_include_directories(cimguizmo PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/ImGuizmo
    ${CMAKE_CURRENT_SOURCE_DIR}/cimgui
)

# Link against cimgui (shared library from Phase 1)
target_link_libraries(cimguizmo cimgui)

# Ensure no "lib" prefix on any platform
set_target_properties(cimguizmo PROPERTIES PREFIX "")

# Install
install(TARGETS cimguizmo
    RUNTIME DESTINATION .
    LIBRARY DESTINATION .
    ARCHIVE DESTINATION .
)
```

- [ ] **Step 2: Test the build locally on Windows**

```bash
cd C:/Projects/cimguizmo
mkdir -p build-test && cd build-test
cmake -A x64 ..
cmake --build . --config Release
```

Run: `ls build-test/Release/cimguizmo.dll`
Expected: file exists

Run: `ls build-test/Release/cimgui.dll`
Expected: file exists (built by add_subdirectory)

- [ ] **Step 3: Clean up test build directory**

```bash
rm -rf build-test
```

- [ ] **Step 4: Commit**

```bash
git add CMakeLists.txt
git commit -m "add CMakeLists.txt for multi-platform shared library build"
```

---

### Task 4: Create GitHub Actions workflow

**Files:**
- Create: `.github/workflows/build.yml`

This workflow mirrors cimgui's `build-alco.yml` but adapted for cimguizmo. Key differences:
- Artifact names use `cimguizmo-` prefix
- Release zip is named `cimguizmo-b10e917-alco-runtimes.zip`
- No changes to the 3-runner / 8-target structure

- [ ] **Step 1: Create the workflow file**

```yaml
name: Build Alco cimguizmo

on:
  workflow_dispatch:
    inputs:
      release_tag:
        description: 'Release tag (e.g. v1.91.3-alco.1)'
        required: true
        type: string

jobs:
  build-windows:
    runs-on: windows-latest
    strategy:
      fail-fast: false
      matrix:
        include:
          - target: win-x64
            cmake_arch: x64
          - target: win-arm64
            cmake_arch: ARM64
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive

      - name: CMake Configure
        run: |
          mkdir build
          cd build
          cmake -A ${{ matrix.cmake_arch }} ..

      - name: Build
        run: cmake --build build --config Release

      - name: Upload Artifact
        uses: actions/upload-artifact@v4
        with:
          name: cimguizmo-${{ matrix.target }}
          path: build/Release/cimguizmo.dll

  build-linux:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        include:
          - target: linux-x64
            toolchain: native
          - target: linux-arm64
            toolchain: linux-arm64
          - target: android-arm64
            toolchain: android
            android_abi: arm64-v8a
          - target: android-x64
            toolchain: android
            android_abi: x86_64
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive

      - name: Install ARM64 Cross-Compiler
        if: matrix.toolchain == 'linux-arm64'
        run: sudo apt-get install -y gcc-aarch64-linux-gnu g++-aarch64-linux-gnu

      - name: Setup Android NDK
        if: matrix.toolchain == 'android'
        uses: nttld/setup-ndk@v1
        id: setup-ndk
        with:
          ndk-version: r26d

      - name: Generate Linux ARM64 Toolchain File
        if: matrix.toolchain == 'linux-arm64'
        run: |
          cat > toolchain-linux-arm64.cmake << 'EOF'
          set(CMAKE_SYSTEM_NAME Linux)
          set(CMAKE_SYSTEM_PROCESSOR aarch64)
          set(CMAKE_C_COMPILER aarch64-linux-gnu-gcc)
          set(CMAKE_CXX_COMPILER aarch64-linux-gnu-g++)
          EOF

      - name: CMake Configure
        shell: bash
        run: |
          mkdir build
          cd build
          ARGS=()
          ARGS+=(-DCMAKE_BUILD_TYPE=Release)
          ARGS+=(-DCMAKE_CXX_FLAGS="-fno-exceptions -fno-rtti")
          if [ "${{ matrix.toolchain }}" = "linux-arm64" ]; then
            ARGS+=(-DCMAKE_TOOLCHAIN_FILE=../toolchain-linux-arm64.cmake)
          elif [ "${{ matrix.toolchain }}" = "android" ]; then
            ARGS+=(-DCMAKE_TOOLCHAIN_FILE=${{ steps.setup-ndk.outputs.ndk-path }}/build/cmake/android.toolchain.cmake)
            ARGS+=(-DANDROID_ABI=${{ matrix.android_abi }})
            ARGS+=(-DANDROID_PLATFORM=android-21)
          fi
          cmake "${ARGS[@]}" ..

      - name: Build
        run: cmake --build build

      - name: Upload Artifact
        uses: actions/upload-artifact@v4
        with:
          name: cimguizmo-${{ matrix.target }}
          path: build/cimguizmo.so

  build-macos:
    runs-on: macos-latest
    strategy:
      fail-fast: false
      matrix:
        include:
          - target: osx-arm64
            cmake_osx_arch: arm64
          - target: osx-x64
            cmake_osx_arch: x86_64
    steps:
      - uses: actions/checkout@v4
        with:
          submodules: recursive

      - name: CMake Configure
        run: |
          mkdir build
          cd build
          cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_FLAGS="-fno-exceptions -fno-rtti" -DCMAKE_OSX_ARCHITECTURES=${{ matrix.cmake_osx_arch }} ..

      - name: Build
        run: cmake --build build

      - name: Upload Artifact
        uses: actions/upload-artifact@v4
        with:
          name: cimguizmo-${{ matrix.target }}
          path: build/cimguizmo.dylib

  release:
    needs: [build-windows, build-linux, build-macos]
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - name: Download All Artifacts
        uses: actions/download-artifact@v4
        with:
          path: artifacts
          pattern: cimguizmo-*

      - name: Organize and Package
        run: |
          mkdir -p runtimes/win-x64/native
          mkdir -p runtimes/win-arm64/native
          mkdir -p runtimes/linux-x64/native
          mkdir -p runtimes/linux-arm64/native
          mkdir -p runtimes/osx-arm64/native
          mkdir -p runtimes/osx-x64/native
          mkdir -p runtimes/android-arm64/native
          mkdir -p runtimes/android-x64/native

          cp artifacts/cimguizmo-win-x64/cimguizmo.dll runtimes/win-x64/native/
          cp artifacts/cimguizmo-win-arm64/cimguizmo.dll runtimes/win-arm64/native/
          cp artifacts/cimguizmo-linux-x64/cimguizmo.so runtimes/linux-x64/native/
          cp artifacts/cimguizmo-linux-arm64/cimguizmo.so runtimes/linux-arm64/native/
          cp artifacts/cimguizmo-osx-arm64/cimguizmo.dylib runtimes/osx-arm64/native/
          cp artifacts/cimguizmo-osx-x64/cimguizmo.dylib runtimes/osx-x64/native/
          cp artifacts/cimguizmo-android-arm64/cimguizmo.so runtimes/android-arm64/native/
          cp artifacts/cimguizmo-android-x64/cimguizmo.so runtimes/android-x64/native/

          zip -r cimguizmo-${{ inputs.release_tag }}-runtimes.zip runtimes/

      - name: Create Release
        uses: softprops/action-gh-release@v2
        with:
          tag_name: ${{ inputs.release_tag }}
          files: cimguizmo-${{ inputs.release_tag }}-runtimes.zip
```

- [ ] **Step 2: Commit**

```bash
git add .github/workflows/build.yml
git commit -m "add multi-platform build workflow for Alco engine"
```

---

### Task 5: Push and verify workflow

**Files:**
- None (verification only)

- [ ] **Step 1: Push branch to remote**

```bash
git push -u origin b10e917-Alco
```

- [ ] **Step 2: Trigger the workflow**

```bash
gh workflow run build.yml -f release_tag=v1.91.3-alco.1 -R IssacZhuang/cimguizmo
```

- [ ] **Step 3: Watch the workflow run**

```bash
gh run watch -R IssacZhuang/cimguizmo
```

Expected: All 8 targets build successfully. GitHub Release created with `cimguizmo-v1.91.3-alco.1-runtimes.zip` containing all 8 binaries.

- [ ] **Step 4: Verify release artifact structure**

Download the zip and confirm the NuGet layout:
```
runtimes/win-x64/native/cimguizmo.dll
runtimes/win-arm64/native/cimguizmo.dll
runtimes/linux-x64/native/cimguizmo.so
runtimes/linux-arm64/native/cimguizmo.so
runtimes/osx-arm64/native/cimguizmo.dylib
runtimes/osx-x64/native/cimguizmo.dylib
runtimes/android-arm64/native/cimguizmo.so
runtimes/android-x64/native/cimguizmo.so
```
