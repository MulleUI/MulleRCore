# MulleRCore

#### Part of [MulleUI](https://github.com/MulleUI) — UIKit-shaped modular GUI libraries for mulle-objc.

MulleRCore provides platform windows, events and gamepad input via
[raylib](https://github.com/raysan5/raylib). It serves the same role as
MulleGLFW and MulleSDL — a concrete platform backend for MulleUIApplication —
but uses raylib's windowing and input layer instead.



| Release Version                                       | Release Notes  | AI Documentation
|-------------------------------------------------------|----------------|---------------
| ![Mulle kybernetiK tag](https://img.shields.io/github/tag/MulleUI/MulleRCore.svg) [![Build Status](https://github.com/MulleUI/MulleRCore/workflows/CI/badge.svg)](//github.com/MulleUI/MulleRCore/actions) | [RELEASENOTES](RELEASENOTES.md) | [DeepWiki for MulleRCore](https://deepwiki.com/MulleUI/MulleRCore)




## Documentation & Guides

* [API Summary](asset/dox/api/toc)
* [Coder Guide](asset/howto/coder/mulle-r-core)




### You are here

![Overview](overview.dot.svg)





## Add





### Add MulleRCore as a cmake subproject

In your code include its header:

``` c
#include <MulleRCore/MulleRCore.h>
```

Add MulleRCore and its dependencies to your `CMakeLists.txt` with
[FetchContent](https://cmake.org/cmake/help/latest/module/FetchContent.html):

``` cmake
include( FetchContent)

include_directories( SYSTEM "${CMAKE_BINARY_DIR}/include")

set( CRAFTINFO_RAYLIB__CRAFTINFO_TAG "master" CACHE STRING "branch or tag to fetch craftinfo/raylib-craftinfo from")

FetchContent_Declare( CRAFTINFO_RAYLIB__CRAFTINFO
   GIT_REPOSITORY 
   GIT_TAG        "${CRAFTINFO_RAYLIB__CRAFTINFO_TAG}")
FetchContent_MakeAvailable( CRAFTINFO_RAYLIB__CRAFTINFO)

set( CRAFTINFO_MULLE__GFX__CRAFTINFO_TAG "master" CACHE STRING "branch or tag to fetch craftinfo/mulle-gfx-craftinfo from")

FetchContent_Declare( CRAFTINFO_MULLE__GFX__CRAFTINFO
   GIT_REPOSITORY 
   GIT_TAG        "${CRAFTINFO_MULLE__GFX__CRAFTINFO_TAG}")
FetchContent_MakeAvailable( CRAFTINFO_MULLE__GFX__CRAFTINFO)

set( MULLEOBJC_TAG "master" CACHE STRING "branch or tag to fetch MulleObjC from")

FetchContent_Declare( MULLEOBJC
   GIT_REPOSITORY https://github.com/mulle-objc/MulleObjC.git
   GIT_TAG        "${MULLEOBJC_TAG}")
FetchContent_MakeAvailable( MULLEOBJC)

set( MULLEUIAPPLICATION_TAG "master" CACHE STRING "branch or tag to fetch MulleUIApplication from")

FetchContent_Declare( MULLEUIAPPLICATION
   GIT_REPOSITORY https://github.com/MulleUI/MulleUIApplication.git
   GIT_TAG        "${MULLEUIAPPLICATION_TAG}")
FetchContent_MakeAvailable( MULLEUIAPPLICATION)

set( RAYLIB_TAG "master" CACHE STRING "branch or tag to fetch raylib from")

FetchContent_Declare( RAYLIB
   GIT_REPOSITORY https://github.com/raysan5/raylib.git
   GIT_TAG        "${RAYLIB_TAG}")
FetchContent_MakeAvailable( RAYLIB)

set( MULLE__OBJC__TOOLS_TAG "master" CACHE STRING "branch or tag to fetch mulle-objc-tools from")

FetchContent_Declare( MULLE__OBJC__TOOLS
   GIT_REPOSITORY https://github.com/mulle-objc/mulle-objc-tools.git
   GIT_TAG        "${MULLE__OBJC__TOOLS_TAG}")
FetchContent_MakeAvailable( MULLE__OBJC__TOOLS)

set( MULLERCORE_TAG "master" CACHE STRING "branch or tag to fetch MulleRCore from")

FetchContent_Declare( MULLERCORE
   GIT_REPOSITORY https://github.com/MulleUI/MulleRCore.git
   GIT_TAG        "${MULLERCORE_TAG}")
FetchContent_MakeAvailable( MULLERCORE)

target_link_libraries( ${PROJECT_NAME} PUBLIC MulleRCore)
```

Or add to your mulle-sde project with:

``` sh
mulle-sde add github:MulleUI/MulleRCore
```

## Install

Use [mulle-sde](//github.com/mulle-sde) to build and install MulleRCore and all dependencies:

``` sh
mulle-sde install --prefix /usr/local \
   https://github.com/MulleUI/MulleRCore/archive/latest.tar.gz
```

### Manual Installation

Install the requirements:

| Requirements                                 | Description
|----------------------------------------------|-----------------------
| [MulleObjC](https://github.com/mulle-objc/MulleObjC)             | 💎 A collection of Objective-C root classes for mulle-objc
| [MulleUIApplication](https://github.com/MulleUI/MulleUIApplication)             | Part of [MulleUI](https://github.com/MulleUI) — UIKit-shaped modular GUI libraries for mulle-objc.
| [raylib](https://github.com/raysan5/raylib)             | 
| [mulle-objc-tools](https://github.com/mulle-objc/mulle-objc-tools)             | 📒 Lists mulle-objc runtime information contained in executables.

Download the latest [tar](https://github.com/MulleUI/MulleRCore/archive/refs/tags/latest.tar.gz) or [zip](https://github.com/MulleUI/MulleRCore/archive/refs/tags/latest.zip) archive and unpack it.

Install **MulleRCore** into `/usr/local` with [cmake](https://cmake.org):

``` sh
PREFIX_DIR="/usr/local"
cmake -B build                               \
      -DMULLE_SDK_PATH="${PREFIX_DIR}"       \
      -DCMAKE_INSTALL_PREFIX="${PREFIX_DIR}" \
      -DCMAKE_PREFIX_PATH="${PREFIX_DIR}"    \
      -DCMAKE_BUILD_TYPE=Release &&
cmake --build build --config Release &&
cmake --install build --config Release
```


## Author

[Nat!](https://mulle-kybernetik.com/weblog) for Mulle kybernetiK  



