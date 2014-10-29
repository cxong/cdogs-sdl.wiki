The GCW-Zero is an open-source handheld console, that runs a customized Linux environment.

Therefore most of the [instructions from the Linux guide](Developer-Getting-Started%3A-Linux) also apply and this page will only list the differences.

## Prerequisites
Instead of installing the SDL libraries for your host machine, you need to setup the GCW-Zero Toolchain, it will include the needed libraries.

Instructions and download here: http://www.gcw-zero.com/develop
Reproduced here for convenience:
> Download the latest toolchain

> Become root

> Run the following commands:

    mkdir -p /opt
    cd /opt
    tar jxvf /path/where/you/downloaded/opendingux-gcw0-toolchain.date.tar.bz2

## Clone repo
No differences.

## Run CMake and build
1. Create a build folder, where all generated files will be placed: `mkdir gcw0build ; cd gcw0build`
2. Run CMake with the Toolchain definition file: `cmake -DCMAKE_TOOLCHAIN_FILE="/opt/gcw0-toolchain/usr/share/buildroot/toolchainfile.cmake" ..` (Change the location if needed)
3. Build it: `make`

    [![](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/tn_make_gcw0.png)](https://raw.github.com/cxong/cdogs-sdl/master/wiki/images/getting_started/make_gcw0.png)

There should be a `cdogs-sdl.opk` file now that can be deployed to your device.

## Notes

If you get weird errors about the compiler being broken, note that the toolchain is 32-bit, which means its binaries are incompatible with 64-bit OS unless you install 32-bit compatibility libraries. With Debian/Ubuntu, run this:

    sudo apt-get install ia32-libs