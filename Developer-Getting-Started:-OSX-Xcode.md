## Prerequisites
- Git client ([GitHub for Mac](http://mac.github.com/))
- [CMake](http://www.cmake.org/)
- Xcode
- [SDL 2](https://www.libsdl.org/download-2.0.php),  [SDL_mixer 2](http://www.libsdl.org/projects/SDL_mixer), [SDL_image 2](http://www.libsdl.org/projects/SDL_image) (download and copy frameworks into `/Library/Frameworks`, see the READMEs for more details OR use build/macosx/install-sdl2.sh script to do it)
- protoc version 3.6 (https://github.com/protocolbuffers/protobuf)
- `python3 -m pip install protobuf`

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

## If Xcode crashes when running

This is most likely due to SDL2 framework not being signed properly; Xcode will crash when encountering an unsigned framework. See this page for a workaround: http://stackoverflow.com/a/24559954/2038264