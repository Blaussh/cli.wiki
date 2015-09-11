# Content-addressable cache
Caching dependencies by their content hash will allow npm to be faster, consume less bandwidth, and support offline operation more naturally.
- package tarballs indexed by `shasum`
- [`#5610`](https://github.com/npm/npm/pull/5610): package metadata organized per registry
- first-class offline support for `npm install`
- add `shasum` to `npm-shrinkwrap.json` to allow shrinkwrapped installs to minimize bandwidth usage
- [`#3141`](https://github.com/npm/npm/issues/3141): cause install to error when installed package no longer matches shasum in shrinkwrap
- [`#3581`](https://github.com/npm/npm/issues/3581): Ensure that shrinkwrap file is written consistently.
- Maybe also allow users to decide which fields are included in `npm-shrinkwrap.json`, e.g. not including (or maybe even rewriting) `resolved` tarballs.
