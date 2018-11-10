1. Update version variables in CMakeLists.txt
1. [Make a GitHub release](https://github.com/cxong/cdogs-sdl/releases) ([instructions](https://github.com/blog/1547-release-your-software)) ([release notes style](./Release-Notes-Style)), mark as pre-release
   - Separate C-Dogs and Editor sections
   - Look at the [release milestone](https://github.com/cxong/cdogs-sdl/milestones) as well as [commits since the last release](https://github.com/cxong/cdogs-sdl/commits/master) for changes, and write the release notes
   - Windows, macOS, Linux and GCW-Zero platforms will be automatically built by Travis CI / Appveyor
1. Test under platforms: Windows XP, Windows Vista/7/8/10, Linux, macOS, GCW-Zero
   - Test both game and editor
1. Make new blog post at http://cxong.github.io/cdogs-sdl/
1. Update the version number in `_config.yml` so that the download links are updated
1. Make and include any screenshots showing new features
1. GCW-Zero: make release announcement at http://boards.dingoonity.org/gcw-releases/c-dogs-sdl
1. Spread the word!