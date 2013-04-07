## Prerequisites
- Git client ([TortoiseGit](http://code.google.com/p/tortoisegit/))
- [CMake](http://www.cmake.org/)
- [Visual Studio](https://www.microsoft.com/visualstudio/eng/)
- [SDL 1.2 development libraries](http://www.libsdl.org/release/SDL-devel-1.2.15-VC.zip)
- [SDL_mixer 1.2 development libraries](http://www.libsdl.org/projects/SDL_mixer/release/SDL_mixer-devel-1.2.12-VC.zip)

## Clone repo
#### Repo URL: https://github.com/cxong/cdogs-sdl.git
1. Right-click where you want to clone the repo (e.g. `C:\`), select "Git Clone..."

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_git_clone.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/git_clone.png)
1. In clone dialog, enter the repo URL

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_clone_dialog.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/clone_dialog.png)
1. Cloning...

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_clone_progress.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/clone_progress.png)
1. You should now see the repo contents in `C:\cdogs-sdl`

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_clone_contents.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/clone_contents.png)

1. Right click in `C:\cdogs-sdl` and select "TortoiseGit > Submodule Update" to get the submodules as well (just [tinydir](https://github.com/cxong/tinydir)).

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_submodule_update.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/submodule_update.png)

## Install SDL/SDL_mixer development libraries
There are many instructions for installing SDL for visual studio, but unfortunately CMake's Windows SDL support is quite poor, so these instructions are designed to support CMake as well.

1. Choose a location for the SDL libraries (e.g. `C:\dev`).
1. Copy the contents of the SDL_1.2.XX subfolder to `C:\dev` (so you should have the folders `C:\dev\include`, `C:\dev\lib` etc.)

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_sdl_copy.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/sdl_copy.png)
1. Do the same for SDL_mixer, combining the contents of the include and lib folders. However, you should also copy the contents of those folders to `C:\dev` for CMake's benefit (just `SDL_mixer.h` and `SDL_mixer.lib`).

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_sdl_mixer_copy.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/sdl_mixer_copy.png)
1. In `C:\dev\lib`, there are `x86` and `x64` versions of the same libraries. Copy the `.lib` files in `x86` to the `lib` folder.

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_sdl_x86_lib_copy.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/sdl_x86_lib_copy.png)
1. Copy the `.dll` files to the `C:\cdogs-sdl` folder

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_sdl_dll_copy.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/sdl_dll_copy.png)
1. Create an environment variable `SDLDIR` that points to `C:\dev`

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_sdl_envvar.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/sdl_envvar.png)

## Run CMake
1. Run CMake: for "Where is the source code:" input `C:\cdogs-sdl\src`, and for "Where to build the binaries:" input `C:\cdogs-sdl`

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