# Decomposed and decoupled internal APIs
The current npm internal API and the architecture it supports make life difficult for other tools that want to use bits of npm's functionality themselves. It also makes testing npm unnecessarily difficult.
- break down the npm configuration hairball
- disentangle npm.config from the entire `install` path, moving reading of those values to the constructor of the installer object. This means install + cache at least. This also means passing the installer object along so that this config is available. This blocks [#8725](https://github.com/npm/npm/issues/8725)
- better separation of responsibilities between the cache, the registry client, and the installer
- `npm-cache` becomes a standalone package
- `npm-installer` becomes a standalone package
- `npm-registry-client` becomes a per-registry object
- [`#8091`](https://github.com/npm/npm/issues/8091): only print the `run-script` banner to TTYs
- `npm-package-arg` and `realize-package-data` need refactoring to differentiate between "here is a blob that someone gave me on the command line, figure out what bits it is" and "here's a thing I KNOW is a name, and here is a thing I KNOW is a version/tag/local part". Because these are conflated, error messages are less clear than they need to be and much pointless string concatenation is happening.
