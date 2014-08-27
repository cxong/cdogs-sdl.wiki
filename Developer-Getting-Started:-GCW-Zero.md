The GCW-Zero is an open-source handheld console, that runs a customized Linux environment.

Therefore most of the [instructions from the Linux guide](Developer-Getting-Started%3A-Linux) also apply and this page will only list the differences.

## Prerequisites
Instead of installing the SDL libraries for your host machine, you need to setup the GCW-Zero Toolchain, it will include the needed libraries.

Instructions and download here: http://www.gcw-zero.com/develop

## Clone repo
No differences.

## Run CMake and build
1. Create a build folder, where all generated files will be placed: `mkdir gcw0build ; cd gcw0build`
2. Run CMake with the Toolchain definition file: `cmake -DCMAKE_TOOLCHAIN_FILE="/opt/gcw0-toolchain/usr/share/buildroot/toolchainfile.cmake" ..` (Change the location if needed)
3. Build it: `make`
There should be a `cdogs.opk` file now that can be deployed to your device.