# Rethink how `dependencies` / `devDependencies` / `optionalDependencies` / `peerDependencies` / `bundledDependencies` / `browserDependencies`  work
We have a lot of top-level sections that deal with dependency handling, which makes it difficult to deal with new dependency types and also leads to a combinatorial explosion of types (e.g. how do we handle optional `devDependencies`?) that is difficult to read and difficult to explain.
- [`#7864`](https://github.com/npm/npm/issues/7864): Support `optionalDevDependencies`.
