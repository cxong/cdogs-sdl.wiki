## Build DMG
1. Follow the [OSX developer setup](wiki/Developer-Getting-Started:-OSX-Xcode) instructions.

1. Build the `package` target.

1. **Workaround: ** the package build will fail due to missing `src/libhqx.dylib`. Copy it from `src/Debug/libhqx.dylib` and build the `package` target again.

1. The package should be under `C-Dogs SDL-VERSION-OSX.dmg`.