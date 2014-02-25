_Warning: using these instructions will not create a binary that is compatible with Windows XP! For releases, please follow the [MinGW](Developer Getting Started: MinGW) instructions._

## Prerequisites
- Git client ([GitHub for Windows](http://windows.github.com/))
- [CMake](http://www.cmake.org/)
- [Visual Studio](https://www.microsoft.com/visualstudio/eng/)
- SDL development libraries: [SDL 1.2](http://www.libsdl.org/release/SDL-devel-1.2.15-VC.zip), [SDL_mixer 1.2](http://www.libsdl.org/projects/SDL_mixer/release/SDL_mixer-devel-1.2.12-VC.zip), [SDL_image 1.2](http://www.libsdl.org/projects/SDL_image/release/SDL_image-devel-1.2.12-VC.zip), [SDL_net 1.2](http://www.libsdl.org/projects/SDL_net/release/SDL_net-devel-1.2.8-VC.zip)

## Clone repo: GitHub for Windows
_[Instructions for TortoiseGit](wiki/Clone-repo:-TortoiseGit) are also available; these are not recommended_
#### Repo URL: https://github.com/cxong/cdogs-sdl.git
1. Optional: for the purposes of this walkthrough, the clone location is `C:\cdogs-sdl`. To make GitHub for Windows automatically clone to this location, set the default storage directory to `C:\`.

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_gh_windows_options.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/gh_windows_options.png)
    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_gh_storage_directory.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/gh_storage_directory.png)

1. Click the "Clone in Windows" button in the repo website.

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_gh_clone_in_windows.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/gh_clone_in_windows.png)

1. You should now see the repo contents in `C:\cdogs-sdl`

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_clone_contents.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/clone_contents.png)

## Install SDL/SDL_mixer development libraries
There are many instructions for installing SDL for visual studio, but unfortunately CMake's Windows SDL support is quite poor, so these instructions are designed to support CMake as well.

1. Choose a location for the SDL libraries (e.g. `C:\dev`).
1. Copy the contents of the SDL_1.2.XX subfolder to `C:\dev` (so you should have the folders `C:\dev\include`, `C:\dev\lib` etc.)

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_sdl_copy.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/sdl_copy.png)
1. Do the same for SDL_mixer and SDL_image, combining the contents of the include and lib folders. However, you should also copy the contents of those folders to `C:\dev` for CMake's benefit (just `SDL_mixer.h` and `SDL_mixer.lib` for SDL_mixer).

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_sdl_mixer_copy.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/sdl_mixer_copy.png)
1. In `C:\dev\lib`, there are `x86` and `x64` versions of the same libraries. Copy the `.lib` files in `x86` to the `lib` folder.

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_sdl_x86_lib_copy.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/sdl_x86_lib_copy.png)
1. Copy the `.dll` files to the `C:\cdogs-sdl\src` folder

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_sdl_dll_copy.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/sdl_dll_copy.png)
1. Create an environment variable `SDLDIR` that points to `C:\dev`

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_sdl_envvar.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/sdl_envvar.png)

## Run CMake
1. Run CMake: for "Where is the source code:" and "Where to build the binaries:" input `C:\cdogs-sdl`

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_cmake_dialog.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/cmake_dialog.png)
1. Click "Configure", choosing the right Visual Studio version (e.g. VS2012 is VS11); click Finish

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_cmake_generator.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/cmake_generator.png)
    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_cmake_configure.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/cmake_configure.png)
1. Click "Generate"; you should now see Visual Studio projects in `C:\cdogs-sdl`.

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_cmake_generate.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/cmake_generate.png)

## Visual Studio
1. Open `C:\cdogs-sdl\cdogs-sdl.sln`
1. Set the `cdogs-sdl` project as the startup project

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_vs_startup_project.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/vs_startup_project.png)
1. Press F5 to compile and run. You are ready to go!

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_vs_debug.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/vs_debug.png)