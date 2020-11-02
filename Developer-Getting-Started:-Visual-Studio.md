_For pre-2017 Visual Studios, see [Visual Studio Setup](./Visual-Studio-Setup)._

## Prerequisites
- Git client ([GitHub for Windows](http://windows.github.com/))
- [Visual Studio 2019](https://www.visualstudio.com/downloads/)
- [CMake](https://cmake.org)
- [vcpkg](https://github.com/microsoft/vcpkg)
- python
  - pip install protobuf

1. Clone repo
1. Setup vcpkg
1. Run `vcpkg install sdl2 sdl2-image sdl2-mixer protobuf`
1. Install python; run `pip install protobuf`
1. Generate the project using CMake, with `-DCMAKE_TOOLCHAIN_FILE=C:/Users/User/Documents/GitHub/vcpkg/scripts/buildsystems/vcpkg.cmake` (replace with your installed location as prompted by `vcpkg integrate install`
   - Example: `cmake -DCMAKE_TOOLCHAIN_FILE=C:/Users/User/Documents/GitHub/vcpkg/scripts/buildsystems/vcpkg.cmake . -A x64`
   - Note: make sure you match the generated project architecture with the SDL architecture; see https://stackoverflow.com/a/28370892/2038264

1. Open the generated `.sln` file using Visual Studio
1. Set the `cdogs-sdl` project as the startup project

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_vs_startup_project.jpg)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/vs_startup_project.png)
1. Press F5 to compile and run. You are ready to go!

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_vs_debug.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/vs_debug.png)