> WARNING: This document is out of date; C-Dogs SDL is now built using SDL2. Please check back later for updated instructions.

## Prerequisites
- git
- cmake
- libsdl1.2-dev, libsdl-mixer1.2-dev, libsdl-image1.2-dev
- libncurses5-dev
- libphysfs-dev (optional)

## Clone repo
#### Repo URL: https://github.com/cxong/cdogs-sdl.git
1. Clone the repo to a location (e.g. `~/cdogs-sdl`) using `git clone --recursive https://github.com/cxong/cdogs-sdl.git cdogs-sdl`

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_git_clone_linux.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/git_clone_linux.png)

1. You should now see the repo contents in `~/cdogs-sdl`

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_clone_contents_linux.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/clone_contents_linux.png)

1. C-Dogs SDL includes several submodules, some recursively, so use the following git commands: `git submodule init; git submodule update --init --recursive; git submodule update --recursive`

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_submodule_update_linux.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/submodule_update_linux.png)

## Run CMake and build
1. The CMake and build commands are conveniently packaged into the `make.sh` shell script, so just run it

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_make.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/make.png)

1. Run `cdogs-sdl` in src/ directory. You are ready to go!

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_debug.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/debug.png)