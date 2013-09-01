## Prerequisites
- Git client ([GitHub for Mac](http://mac.github.com/))
- [CMake](http://www.cmake.org/)
- [Xcode](https://itunes.apple.com/us/app/xcode/id497799835?ls=1&mt=12)
- [SDL 1.2 libraries](http://www.libsdl.org/release/SDL-1.2.15.dmg)
- [SDL_mixer 1.2 libraries](http://www.libsdl.org/projects/SDL_mixer/release/SDL_mixer-1.2.12.dmg)

## Clone repo: GitHub for Mac
#### Repo URL: https://github.com/cxong/cdogs-sdl.git
1. Click the "Clone in Desktop" button in the repo website.

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_gh_clone_in_desktop.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/gh_clone_in_desktop.png)

1. You should now see the repo contents in `/Users/username/cdogs-sdl`

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_clone_contents_osx.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/clone_contents_osx.png)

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