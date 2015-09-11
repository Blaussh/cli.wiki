# Decomposed and decoupled internal APIs
The current npm internal API and the architecture it supports make life difficult for other tools that want to use bits of npm's functionality themselves. It also makes testing npm unnecessarily difficult.
- break down the npm configuration hairball
- better separation of responsibilities between the cache, the registry client, and the installer
- `npm-cache` becomes a standalone package
- `npm-installer` becomes a standalone package
- `npm-registry-client` becomes a per-registry object
- [`#8091`](https://github.com/npm/npm/issues/8091): only print the `run-script` banner to TTYs
