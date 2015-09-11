# Refinements to shrinkwrap and `bundledDependencies`
When an application is ready for deployment, or when a library with many dependencies (like Hapi) is published for downstream use, it's often useful to take more control over dependency versioning than is available when using semver ranges, even with helpful shortcuts like `^` or `~` involved.

The two ways to handle this right now are shrinkwrap and `bundledDependencies`. Both have been improved in `npm@3`, but both still have rough patches, and it's not clear where the division of responsibilities is between them.
- [`#6566`](https://github.com/npm/npm/issues/6566): shrinkwrap and `npm update` should play more nicely together.
- [`#2679`](https://github.com/npm/npm/issues/2679) [`#6801`](https://github.com/npm/npm/issues/6801): shrinkwrapping an optional dependency turns it into a required dependency.
