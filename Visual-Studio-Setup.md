_Note: these instructions are for Visual Studio pre-2017. 2017 contains CMake integrated, so CMake itself is not required._

## Prerequisites
- [CMake](http://www.cmake.org/)
- [Visual Studio 2013+](https://www.visualstudio.com/downloads/)

## Run CMake
1. Run CMake: for "Where is the source code:" and "Where to build the binaries:" input `C:\cdogs-sdl`

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_cmake_dialog.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/cmake_dialog.png)
1. Click "Configure", choosing Visual Studio 2013; click Finish

1. Click "Generate"; you should now see Visual Studio projects in `C:\cdogs-sdl`.

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_cmake_generate.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/cmake_generate.png)

## Visual Studio
1. Open `C:\cdogs-sdl\cdogs-sdl.sln`
1. Set the `cdogs-sdl` project as the startup project

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_vs_startup_project.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/vs_startup_project.png)
1. Press F5 to compile and run. You are ready to go!

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_vs_debug.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/vs_debug.png)