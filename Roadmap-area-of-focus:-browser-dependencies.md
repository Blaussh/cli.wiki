### Front-end asset installer
To be a good tool for web developers, npm needs to provide good tools for use in building web sites, but at the same time should prioritize supporting existing workflows and being agnostic about how front-end applications are bundled and deployed.
- add new install step for guaranteed flat install
- consistent and repeatable conflict resolution strategy
- hook to call out to front-end packaging tools (browserify, webpack, atomify)
- [`#9456`](https://github.com/npm/npm/issues/9456): @seldo really wants `npm clone`, which is a way to download a tarball, unpack it, and stop
