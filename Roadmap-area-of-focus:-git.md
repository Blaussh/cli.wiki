### Treat git dependencies like registry dependencies
Front-end developers accustomed to Bower expect npm to treat git and registry dependencies the same way.
- [`#3055`](https://github.com/npm/npm/issues/3055), [`#7040`](https://github.com/npm/npm/issues/7040), [`#7627`](https://github.com/npm/npm/pull/7627), [`#8725`](https://github.com/npm/npm/pull/8725): build lifecycle is applied to git dependencies before caching
- [`#3014`](https://github.com/npm/npm/issues/3014), [`#3328`](https://github.com/npm/npm/issues/3328), [`#3347`](https://github.com/npm/npm/issues/3347), [`#3442`](https://github.com/npm/npm/issues/3442), [`#3511`](https://github.com/npm/npm/issues/3511), [`#4527`](https://github.com/npm/npm/issues/4527), [`#5826`](https://github.com/npm/npm/issues/5826): semver range matching applied to git commitishes
- [`#9395`](https://github.com/npm/npm/issues/9395): Handle changes to upstream refs on conflict.
- [`#8480`](https://github.com/npm/npm/issues/8380): Bitbucket breaks because of the way that npm handles upstream auth tokens.
- [`#8055`](https://github.com/npm/npm/issues/8055): Be more intelligent about rebuilding cached git dependencies.
- [`#1876`](https://github.com/npm/npm/issues/1876): Initialize git submodules as part of installing from git.
