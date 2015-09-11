# Better native module build support
npm users struggle to understand how to build native modules, and to figure out what to do when native modules fail to build.
- don't display build failures for `optionalDependencies`
- improved presentation on build failures
- remove dependency floating patches for npm for io.js
- [`#6437`](https://github.com/npm/npm/issues/6437): built-in support for precompiled dependencies
- [`#6529`](https://github.com/npm/npm/issues/6529): allow installation without invoking the native build process to support multi-platform deploys
- [`#8411`](https://github.com/npm/npm/issues/8411): don't rename gypfiles `binding.gyp` when packing
- [`#7479`](https://github.com/npm/npm/issues/7479): Document `--node-gyp`.
