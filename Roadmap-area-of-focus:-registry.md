### Support new features on the primary npm registry
The npm registry and www teams are adding a bunch of interesting and useful new features to the registry, and the CLI is going to add features to allow users to take advantage of those features directly from the command line.
- [`#6418`](https://github.com/npm/npm/issues/6418): handle multiple (scoped) packages exporting binaries in the same name
- `npm access` / `npm team` supports editing user membership in organizations and teams, as well as granting access to packages
- `npm registry` supports configuration for multiple registries
- [`#4151`](https://github.com/npm/npm/issues/4151): `npm adduser` and `npm login` are separate commands
- [`#6804`](https://github.com/npm/npm/issues/6804): `npm info @scope` should give a more intelligible error message and not discard the error returned by the registry for something that looks like a valid scope name.
