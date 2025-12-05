# imgui_min

A minimal, editor-oriented packaging of **Dear ImGui (docking branch)** with the specific files needed for:

- Docking-enabled UI
- GLFW backend
- OpenGL3 backend

This repository is intentionally **not** a full mirror of upstream ImGui.  
It is a curated subset meant to keep an engine/editor dependency footprint small and predictable.

---

## Why this repo exists

For modular engine architectures, it is often desirable that:

- the **engine/core remains UI-agnostic**
- UI libraries are consumed **only by client tools** (e.g., the Editor)
- the dependency is **small, stable, and easy to vendor**
- build scripts can fetch a single compact repo instead of a large multi-example tree

This repository supports that workflow.

---

## Contents

This repo includes the minimum set of source and headers commonly required for
ImGui docking with GLFW + OpenGL3:

### Core
- imgui.h  
- imgui_internal.h  
- imconfig.h  
- imgui.cpp  
- imgui_draw.cpp  
- imgui_widgets.cpp  
- imgui_tables.cpp  
- imgui_demo.cpp *(optional; can be compiled via a flag)*

### STB headers bundled by ImGui
- imstb_rectpack.h  
- imstb_textedit.h  
- imstb_truetype.h  

### Backends
- backends/imgui_impl_glfw.h  
- backends/imgui_impl_glfw.cpp  
- backends/imgui_impl_opengl3.h  
- backends/imgui_impl_opengl3.cpp  
- backends/imgui_impl_opengl3_loader.h  

### License
- LICENSE

---

## Suggested repository layout

```
imgui/
  imgui.h
  imgui_internal.h
  imconfig.h
  imgui.cpp
  imgui_draw.cpp
  imgui_widgets.cpp
  imgui_tables.cpp
  imgui_demo.cpp
  imstb_rectpack.h
  imstb_textedit.h
  imstb_truetype.h
  LICENSE
  README.md
  backends/
    imgui_impl_glfw.h
    imgui_impl_glfw.cpp
    imgui_impl_opengl3.h
    imgui_impl_opengl3.cpp
    imgui_impl_opengl3_loader.h
```

---

## Integration (CMake example)

Assuming you already provide GLFW and GLAD:

```cmake
set(IMGUI_DIR "${CMAKE_SOURCE_DIR}/projects/shared/third_party/imgui")

set(IMGUI_SOURCES
  ${IMGUI_DIR}/imgui.cpp
  ${IMGUI_DIR}/imgui_draw.cpp
  ${IMGUI_DIR}/imgui_widgets.cpp
  ${IMGUI_DIR}/imgui_tables.cpp
  ${IMGUI_DIR}/backends/imgui_impl_glfw.cpp
  ${IMGUI_DIR}/backends/imgui_impl_opengl3.cpp
)

option(SCF_IMGUI_ENABLE_DEMO "Compile imgui_demo.cpp" ON)
if (SCF_IMGUI_ENABLE_DEMO)
  list(APPEND IMGUI_SOURCES ${IMGUI_DIR}/imgui_demo.cpp)
endif()

add_library(imgui STATIC ${IMGUI_SOURCES})

target_include_directories(imgui PUBLIC
  ${IMGUI_DIR}
  ${IMGUI_DIR}/backends
)

target_compile_definitions(imgui PUBLIC
  IMGUI_ENABLE_DOCKING=1
  IMGUI_ENABLE_VIEWPORTS=1
  IMGUI_DEFINE_MATH_OPERATORS
  IMGUI_IMPL_OPENGL_LOADER_GLAD
)

target_link_libraries(imgui PUBLIC glfw::glfw glad::glad)
add_library(imgui::imgui ALIAS imgui)
```

---

## Versioning policy

This repository typically follows the upstream docking branch version used by the editor.
When upgrading:

1. Replace the files in this repo with the matching upstream versions.
2. Keep `imconfig.h` aligned with your project needs.
3. Verify backend compatibility (GLFW/OpenGL3).
4. Run editor UI smoke tests.

---

## Scope

- Intended for **editor/tooling targets**.
- Not recommended for engine/core libraries that aim to stay UI-agnostic.
- If another client project needs ImGui, it can link this repo independently.

---

## License

Dear ImGui is distributed under the MIT license.  
See `LICENSE`.
