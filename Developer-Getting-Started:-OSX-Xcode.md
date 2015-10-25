> WARNING: This document is out of date; C-Dogs SDL is now built using SDL2. Please check back later for updated instructions.

## Prerequisites
- Git client ([GitHub for Mac](http://mac.github.com/))
- [CMake](http://www.cmake.org/)
- [Xcode](https://itunes.apple.com/us/app/xcode/id497799835?ls=1&mt=12)
- [SDL 1.2](http://www.libsdl.org/release/SDL-1.2.15.dmg),  [SDL_mixer 1.2](http://www.libsdl.org/projects/SDL_mixer/release/SDL_mixer-1.2.12.dmg), [SDL_image 1.2](http://www.libsdl.org/projects/SDL_image/release/SDL_image-1.2.12.dmg) (download and copy frameworks into `/Library/Frameworks`, see the READMEs for more details)

## Clone repo: GitHub for Mac
#### Repo URL: https://github.com/cxong/cdogs-sdl.git
1. Click the "Clone in Desktop" button in the repo website.

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_gh_clone_in_desktop.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/gh_clone_in_desktop.png)

1. You should now see the repo contents in `/Users/username/cdogs-sdl`

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_clone_contents_osx.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/clone_contents_osx.png)

## Run CMake
1. Run CMake: for "Where is the source code:" and "Where to build the binaries:", input `/Users/username/cdogs-sdl`

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_cmake_dialog_osx.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/cmake_dialog_osx.png)
1. Click "Configure", using Xcode as the generator; click Done

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_cmake_generator_xcode.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/cmake_generator_xcode.png)
    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_cmake_configure_osx.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/cmake_configure_osx.png)
1. Click "Generate"; you should now see an Xcode project in `/Users/username/cdogs-sdl`.

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_cmake_generate_osx.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/cmake_generate_osx.png)

## Xcode
1. Open `/Users/username/cdogs-sdl/cdogs-sdl.xcodeproj`
1. Set the `cdogs-sdl` project as the active scheme (32-bit or 64-bit as desired)

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_xcode_active_scheme.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/xcode_active_scheme.png)
1. Edit the `cdogs-sdl` scheme (Product > Scheme > Edit Scheme), and set the Working Directory to `/Users/username/cdogs-sdl/src`

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_xcode_working_dir.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/xcode_working_dir.png)
1. Click the Run button to compile and run. You are ready to go!

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_xcode_debug.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/xcode_debug.png)

## Misc

If the project won't build because certain SDL library headers cannot be found (e.g. sdl_mixer.h or sdl_net.h), try copying them from the Headers folder into SDL's Headers folder. E.g. for `sdl_mixer.h`, copy it from `/Library/Frameworks/SDL_mixer.framework/Headers` to `/Library/Frameworks/SDL.framework/Headers`.