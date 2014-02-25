## Prerequisites
- Git client ([GitHub for Windows](http://windows.github.com/))
- [CMake](http://www.cmake.org/)
- [MinGW](http://mingw.org/)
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

## Install SDL development libraries
These instructions install SDL libraries into MinGW, but unfortunately CMake's Windows SDL support is quite poor, so these instructions are also designed to support CMake as well. Please make sure these instructions are followed correctly and in order!

1. From the contents of the SDL-1.2.XX package, copy the contents of `bin` to `C:\MinGW\bin`, `include` into `C:\MinGW\include`, and `lib` into `C:\MinGW\lib` (so you should have the files `C:\MinGW\bin\sdl-config`, `C:\MinGW\include\SDL\SDL.h`, `C:\MinGW\lib\libSDL.dll.a` etc.)

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_sdl_mingw_copy.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/sdl_mingw_copy.png)
1. Do the same for SDL_mixer and SDL_image, combining the contents of the include and lib folders. However, you should also copy the DLLs e.g. `SDL_mixer.dll` to `C:\MinGW` for CMake's benefit.

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_sdl_mixer_mingw_copy.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/sdl_mixer_mingw_copy.png)

1. Copy the `.dll` files to the `C:\cdogs-sdl\src` folder

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_sdl_dll_copy.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/sdl_dll_copy.png)
1. Create an environment variable `SDLDIR` that points to `C:\MinGW`

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_sdl_mingw_envvar.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/sdl_mingw_envvar.png)

## Run CMake
_CMake MinGW support is buggy; make sure to follow these instructions carefully!_

1. Run CMake in Windows: for "Where is the source code:" and "Where to build the binaries:" input `C:\cdogs-sdl`

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_cmake_dialog_mingw.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/cmake_dialog_mingw.png)
1. Click "Configure", choosing `MinGW Makefiles`; click Finish.

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_cmake_generator_mingw.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/cmake_generator_mingw.png)
    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_cmake_configure_mingw.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/cmake_configure_mingw.png)
1. Open MinGW shell and navigate to `/c/cdogs-sdl`. Run `./make.sh` and C-Dogs SDL should configure and build.

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_make_mingw.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/make_mingw.png)
1. If the last step didn't work (perhaps the wrong order was followed), open CMake Windows and select `File > Delete Cache`, and start this section over.

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_cmake_delete_cache.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/cmake_delete_cache.png)
1. Run `cdogs-sdl`. You are ready to go!

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_vs_debug.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/vs_debug.png)