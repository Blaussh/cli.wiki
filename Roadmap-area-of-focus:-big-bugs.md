# Significant defects
Some bugs are big enough to fix and important enough that they belong in here.
- [`#5082`](https://github.com/npm/npm/issues/5082): npm loses `index.js` on publish sometimes, for reasons known only to the spirit world.
- [`#6855`](https://github.com/npm/npm/issues/6855): Clean out `$TMPDIR` after installs.
- [`#2866`](https://github.com/npm/npm/issues/2866): npm doesn't support certain (badly-behaved) proxies that don't implement HTTP `CONNECT`
- [`#8614`](https://github.com/npm/npm/issues/8614): npm doesn't pack scoped bundledDependencies properly (at least in `npm@2`)
- [`#8231`](https://github.com/npm/npm/issues/8231): npm nukes dist-tags even when a new one doesn't get se
- [`#8166`](https://github.com/npm/npm/issues/8166): `graceful-fs` is sometimes not capturing EMFILE -- maybe fixed in `npm@2.12.0`?
- [`#7843`](https://github.com/npm/npm/issues/7843): `package.json` on registry is sometimes different from `package.json` in package tarball, and THEY SHOULD BE THE SAME.
- [`#7175`](https://github.com/npm/npm/issues/7175): `npm rebuild` should not bail out when the rebuild of an optional dependency fails.
- [`#6867`](https://github.com/npm/npm/issues/6867): Can't un-deprecate a deprecated package because deprecate currently requires a non-blank deprecation message
