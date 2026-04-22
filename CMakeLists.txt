cmake_minimum_required(VERSION 3.15)
cmake_policy(SET CMP0091 NEW)
project(cimguizmo)

set(CMAKE_CXX_STANDARD 11)

# Phase 1: Build cimgui shared library (provides headers + link target)
set(IMGUI_STATIC "no" CACHE STRING "Build cimgui as static" FORCE)
add_subdirectory(cimgui)

# Phase 2: Build cimguizmo shared library
#
# On Windows: ImGui C++ symbols are not exported from cimgui.dll (only CIMGUI_API
# C wrappers are exported). The GImGui global variable in particular cannot be
# reliably exported across DLL boundaries. Solution: compile imgui sources directly
# into cimguizmo (same pattern used by Alco's NativeBuild).
#
# On Linux/macOS/Android: All symbols are exported by default from shared libraries,
# so cimguizmo can simply link against cimgui. This keeps cimguizmo binaries small.

set(CIMGUIZMO_STATIC "no" CACHE STRING "Build as a static library")

file(GLOB CIMGUIZMO_SOURCES
    cimguizmo.cpp
    ImGuizmo/ImGuizmo.cpp
)

if(WIN32)
    # Embed imgui sources to resolve ImGui C++ symbols (including GImGui)
    if(EXISTS ${CMAKE_CURRENT_SOURCE_DIR}/cimgui/imgui/imgui_tables.cpp)
        list(APPEND CIMGUIZMO_SOURCES cimgui/imgui/imgui_tables.cpp)
    endif()
    list(APPEND CIMGUIZMO_SOURCES
        cimgui/imgui/imgui.cpp
        cimgui/imgui/imgui_draw.cpp
        cimgui/imgui/imgui_demo.cpp
        cimgui/imgui/imgui_widgets.cpp
    )
endif()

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
    list(APPEND CIMGUIZMO_LIBRARIES imm32)
endif()

# Include paths
target_include_directories(cimguizmo PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/ImGuizmo
    ${CMAKE_CURRENT_SOURCE_DIR}/cimgui
    ${CMAKE_CURRENT_SOURCE_DIR}/cimgui/imgui
)

# Link: Windows embeds imgui so only needs system libs; others link against cimgui
if(WIN32)
    target_link_libraries(cimguizmo ${CIMGUIZMO_LIBRARIES})
else()
    target_link_libraries(cimguizmo cimgui)
endif()

set_target_properties(cimguizmo PROPERTIES PREFIX "")

install(TARGETS cimguizmo
    RUNTIME DESTINATION .
    LIBRARY DESTINATION .
    ARCHIVE DESTINATION .
)
