# Optikos

A lightweight cross-platform C++ UI framework.

![demo](https://github.com/IlanVinograd/Optikos/blob/main/res/images/example1.gif?raw=true)

---

Optikos provides a simple API for building desktop UIs in C++ — buttons, sliders, text inputs, scrollable containers, and image rendering out of the box.

![example](https://github.com/IlanVinograd/Optikos/blob/main/res/images/example2.png?raw=true)

[example1.cpp](https://github.com/IlanVinograd/Optikos/blob/main/examples/example1.cpp)

## Example

```cpp
#include <iostream>
#include <memory>
#include "optikos.hpp"

int main()
{
    Optikos::Optikos app("Hello", 800, 480);

    auto btn = std::make_unique<Optikos::Button>(120, 30, Optikos::Vec2(20, 20), "Click me");
    btn->setEvent([]() { std::cout << "Clicked!\n"; });
    app.addWidget(1, std::move(btn));

    while (!app.should_close())
    {
        app.begin();
        app.end();
    }
}
```

---

## Backends

|          | GLFW | SDL |
|----------|------|-----|
| Windows  | Yes  | No  |
| Linux    | Yes  | No  |
| macOS    | Yes  | No  |

|          | OpenGL | Vulkan | DirectX | WebGPU |
|----------|--------|--------|---------|--------|
| Renderer | Yes    | Yes    | No      | No     |

---

## Getting Started

Add Optikos to your project via CMake `FetchContent`. No external package managers (`vcpkg` / `conan`) are required.

### Option 1: OpenGL Backend

```cmake
cmake_minimum_required(VERSION 3.20)
project(TestApp LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(OPTIKOS_RENDERER "OPENGL" CACHE STRING "" FORCE)
set(OPTIKOS_PLATFORM "GLFW"   CACHE STRING "" FORCE)
set(OPTIKOS_INPUT    "GLFW"   CACHE STRING "" FORCE)

include(FetchContent)
FetchContent_Declare(
    Optikos
    GIT_REPOSITORY https://github.com/spaceengineworks/Optikos.git
    GIT_TAG main
    GIT_SUBMODULES_RECURSE ON
)
FetchContent_MakeAvailable(Optikos)

add_executable(TestApp main.cpp)

target_link_libraries(TestApp PRIVATE
    Optikos::Optikos
)

target_compile_definitions(TestApp PRIVATE
    OPTIKOS_RES_DIR="${optikos_SOURCE_DIR}/res/"
)

optikos_copy_resources(TestApp)
```

### Option 2: Vulkan Backend

Requires the [Vulkan SDK](https://vulkan.lunarg.com/) installed on your system.

```cmake
cmake_minimum_required(VERSION 3.20)
project(TestApp LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(OPTIKOS_RENDERER "VULKAN" CACHE STRING "" FORCE)
set(OPTIKOS_PLATFORM "GLFW"   CACHE STRING "" FORCE)
set(OPTIKOS_INPUT    "GLFW"   CACHE STRING "" FORCE)

include(FetchContent)
FetchContent_Declare(
    Optikos
    GIT_REPOSITORY https://github.com/spaceengineworks/Optikos.git
    GIT_TAG main
    GIT_SUBMODULES_RECURSE ON
)
FetchContent_MakeAvailable(Optikos)

add_executable(TestApp main.cpp)

target_link_libraries(TestApp PRIVATE
    Optikos::Optikos
)

target_compile_definitions(TestApp PRIVATE
    OPTIKOS_RES_DIR="${optikos_SOURCE_DIR}/res/"
)

optikos_copy_resources(TestApp)
```

---

## Build (Windows)

```powershell
cmake -B build
cmake --build build
.\build\Debug\TestApp.exe
```

With profiling:

```powershell
cmake -B build -DOPTIKOS_ENABLE_PROFILING=ON -DENABLE_GPU_PROFILING=ON
cmake --build build
.\build\Debug\TestApp.exe
```