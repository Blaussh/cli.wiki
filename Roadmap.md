# Team focus
## For the week of 2015-09-08:
### [@othiym23](https://github.com/othiym23) / Forrest L Norvell (Twitter: [@othiym23](https://twitter.com/othiym23))
1. Bootstrap the `next` and `later` sections of the tactical roadmap.
2. Update npm's [release process](https://github.com/npm/npm/wiki/Release-Process) to reflect what the team is actually doing.
3. Break this road map into smaller pieces.
4. More banging on Travis (I'd love to get tests passing reliably for at least npm).

### [@iarna](https://github.com/iarna) / Rebecca Turner (Twitter: [@ReBeccaOrg](https://twitter.com/ReBeccaOrg))
1. [#9394](https://github.com/npm/npm/issues/9394) Earlier fix to not remove symlinks that we don't own results in Windows cmd shims not being removed. (Caused by [#9198](https://github.com/npm/npm/pull/9198))
2. [#8826](https://github.com/npm/npm/issues/8826) Performance testing!! I've got a list of tests I want to run, so we'll get these into a pull request along with some baseline numbers and further steps.
3. [#9285](https://github.com/npm/npm/issues/9285) Make misc cruft in your node_modules not cause npm@3 to error out.

### [@zkat](https://github.com/zkat) / Kat Marchán (Twitter: [@maybekatz](https://twitter.com/maybekatz))
1. Land graceful-fs patches for node's sake
2. Find ways to follow the node development firehose
3. Take care of writing tests + reviewing remaining PRs for this week
4. npm 2.x release

# Tactical Roadmap
## `npm@3`
The immediate future of npm@3's beta can be tracked via milestones tagged to it.

For release the week of 9/8:
- [v3.3.3](https://github.com/npm/npm/milestones/3.x-next) Maybe finish off the last blockers to making 3.x stable? Maybe maybe?

For release of the week of 9/14:
- [v3.3.4](https://github.com/npm/npm/milestones/3.x-next-next)

## `npm@2`
The `npm@2` release series has been relatively quiet over the last few weeks as work proceeds on CLI support for the upcoming team and organization support on the primary npm registry.

# Strategic Roadmap
## Goals
- Consistency: when you run `npm install`, you'll get the same result every time, assuming your dependencies haven't changed. When you update `package.json` and push it, when your colleagues pull it down and run `npm install`, they get the same tree on disk that you did (again, assuming that no dependencies have been updated in the interim). `npm shrinkwrap` will do the same, only with stronger guarantees.
- Robustness: npm does not crash inexplicably, and when it does fail, it gives clear, actionable feedback on what went wrong and what to do next. It handles edge cases gracefully, and as much as possible, avoids surprises.
- Performance: modern webapps and the small module philosophy result in large, complicated installs. npm will perform these installs efficiently enough to be unobtrusive.

## Overview
The npm CLI team ships features when they're ready. npm is a popular open-source project, and as such has [many outstanding feature requests](https://github.com/npm/npm/labels/feature-request). The core team can't possibly get to all of them, and so this page is a distillation of what [@othiym23](https://github.com/othiym23), the team lead, believes are the most important product enhancements and pieces of technical debt to address over the next 6-18 months.

## Areas of focus
- <a name="treat-git-dependencies-like-registry-dependencies"></a>[[Treat git dependencies like registry dependencies.|Roadmap-area-of-focus:-git]]
- <a name="support-new-features-on-the-primary-npm-registry"></a>[[Support new features on the primary npm registry.|Roadmap-area-of-focus:-registry]]
- <a name="front-end-asset-installer"></a>[[Front-end asset installer.|Roadmap-area-of-focus:-browser-dependencies]]
- <a name="better-native-module-build-support"></a>[[Better native module build support.|Roadmap-area-of-focus:-native-modules]]
- <a name="npm-search-is-a-pile-of-smoldering-debris"></a>[[`npm search` is a pile of smoldering debris.|Roadmap-area-of-focus:-search]]
- <a name="refinements-to-shrinkwrap-and-bundleddependencies"></a>[[Refinements to shrinkwrap and `bundledDependencies`.|Roadmap-area-of-focus:-bundling]]
- <a name="refinements-to-npm-link--npm-install---link-and-local-dependencies"></a>[[Refinements to `npm link` / `npm install --link` and local dependencies.|Roadmap-area-of-focus:-link]]
- <a name="simplify-working-with-packagejson"></a>[[Simplify working with `package.json`.|Roadmap-area-of-focus:-package-json]]
- <a name="integration-with-non-node-runtimes"></a>[[Integration with non-Node runtimes.|Roadmap-area-of-focus:-non-node]]
- <a name="improve-npm-performance"></a>[[Improve npm's performance.|Roadmap-area-of-focus:-performance]]
- <a name="content-addressable-cache"></a>[[Rewrite npm's cache to be content-addressable.|Roadmap-area-of-focus:-cache]]
- <a name="supportability"></a>[[Improve supportability.|Roadmap-area-of-focus:-supportability]]
- <a name="usability-assessment-and-ux-overhaul"></a>[[Assess npm's usability and overhaul its user experience.|Roadmap-area-of-focus:-ux]]

### Trust and provenance
The npm team and the user community agree that it would be valuable to have some way of preventing the publishing of malicious code on the registry. While it's not sufficient, a good first step is supporting signed packages with some means of validating the identity of signers. About the only firm requirement thus far is that it not require GnuPG / PGP, as this is more or less incompatible with the goal of getting all package publishers using signing without making it more difficult for new publishers to get up and running with npm.

### Linting
description TK
- [`#8339`](https://github.com/npm/npm/issues/8339): warn when package size is over a given size
- [`#7269`](https://github.com/npm/npm/issues/7269): warn on unpublishable name

### Revamped test suite
The team and project collaborators need to feel more confident in npm's quality when developing and releasing new versions of npm. Downstream packagers of npm need a test suite that is better suited to the needs of large-scale continuous integration and testing on Windows.
- remaining legacy tests converted into tap tests
- `test/disabled` converted into tap tests
- coverage / coveralls reporting
- test suite passing consistently in continuous integration on Linux (Travis)
- test suite passing (and as complete as possible) on Windows
- test suite passing consistently in continuous integration on Windows (Appveyor)
- tests separated into unit, functional (network-free), function (networked), and integration categories
- improved integration with Node.js / io.js `test-ci` tasks

### Improved Windows integration
- standalone installer: Front-end developers and users in corporate environments are often unfamiliar with Node and npm, and just want a working installer for tooling.
- [`#6413`](https://github.com/npm/npm/issues/6413) Upgrading npm on Windows should not cause it to start putting packages in a new and bad place.

### Decomposed and decoupled internal APIs
The current npm internal API and the architecture it supports make life difficult for other tools that want to use bits of npm's functionality themselves. It also makes testing npm unnecessarily difficult.
- break down the npm configuration hairball
- better separation of responsibilities between the cache, the registry client, and the installer
- `npm-cache` becomes a standalone package
- `npm-installer` becomes a standalone package
- `npm-registry-client` becomes a per-registry object
- [`#8091`](https://github.com/npm/npm/issues/8091): only print the `run-script` banner to TTYs

### Rethink how `dependencies` / `devDependencies` / `optionalDependencies` / `peerDependencies` / `bundledDependencies` / `browserDependencies`  work
We have a lot of top-level sections that deal with dependency handling, which makes it difficult to deal with new dependency types and also leads to a combinatorial explosion of types (e.g. how do we handle optional `devDependencies`?) that is difficult to read and difficult to explain.
- [`#7864`](https://github.com/npm/npm/issues/7864): Support `optionalDevDependencies`.

### ES2015 module cowpaths
JavaScript almost has a standard module system. Once it has a module loader and support has landed in browsers, the JavaScript developer community will be able to consolidate on a single module syntax. The npm project has an opportunity to provide leadership here, and would be foolish not to take it.
- [`#9459`](https://github.com/npm/npm/issues/9459): npm should support a conventional entry point for webpack / ES2015+ modules / other module loaders.

### Footguns
There's no reason for these issues to exist. Either they're glaring usability faults, or they're issues that are easy to trigger and hard to spot.
- [`#8784`](https://github.com/npm/npm/issues/8784): Space between `npm unpublish package @version` causes a very bad thing to happen

### Significant defects
Some bugs are big enough to fix and important enough that they belong in here.
- [`#5082`](https://github.com/npm/npm/issues/5082): npm loses `index.js` on publish sometimes, for reasons known only to the spirit world.
- [`#6855`](https://github.com/npm/npm/issues/6855): Clean out `$TMPDIR` after installs.
- [`2866`](https://github.com/npm/npm/issues/2866): npm doesn't support certain (badly-behaved) proxies that don't implement HTTP `CONNECT`
- [`#8614`](https://github.com/npm/npm/issues/8614): npm doesn't pack scoped bundledDependencies properly (at least in `npm@2`)
- [`#8231`](https://github.com/npm/npm/issues/8231): npm nukes dist-tags even when a new one doesn't get se
- [`#8166`](https://github.com/npm/npm/issues/8166): `graceful-fs` is sometimes not capturing EMFILE -- maybe fixed in `npm@2.12.0`?
- [`#7843`](https://github.com/npm/npm/issues/7843): `package.json` on registry is sometimes different from `package.json` in package tarball, and THEY SHOULD BE THE SAME.
- [`#7175`](https://github.com/npm/npm/issues/7175): `npm rebuild` should not bail out when the rebuild of an optional dependency fails.
- [`#6867`](https://github.com/npm/npm/issues/6867): Can't un-deprecate a deprecated package because deprecate currently requires a non-blank deprecation message
