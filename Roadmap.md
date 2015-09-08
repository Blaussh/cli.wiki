# Team focus

## For the week of 2015-09-08:

### [@othiym23](https://github.com/othiym23) / Forrest L Norvell (Twitter: [@othiym23](https://twitter.com/othiym23))

get this page functional:

1. Get npm dependencies passing reliably under Travis.
2. Handle this week's `npm@3` release, because [@iarna](https://github.com/iarna) will be on the road.
3. Create `next` and `after` buckets to add to the tactical road map.
4. Break areas of focus out to separate pages with a list from `/Roadmap`.
5. Create an issue label for each area of focus.
6. Attach label to issues (creating issues for each label).

### [@iarna](https://github.com/iarna) / Rebecca Turner (Twitter: [@ReBeccaOrg](https://twitter.com/ReBeccaOrg))

1. [#9394](https://github.com/npm/npm/issues/9394) Earlier fix to not remove symlinks that we don't own results in Windows cmd shims not being removed. (Caused by [#9198](https://github.com/npm/npm/pull/9198))
2. [#8826](https://github.com/npm/npm/issues/8826) Performance testing!! I've got a list of tests I want to run, so we'll get these into a pull request along with some baseline numbers and further steps.
3. [#9285](https://github.com/npm/npm/issues/9285) Make misc cruft in your node_modules not cause npm@3 to error out.

### [@zkat](https://github.com/zkat) / Kat Marchán (Twitter: [@maybekatz](https://twitter.com/maybekatz))

1. Write tests for #8841 (finally)
2. npm/issue-tracket#164
3. Figure out if there's anything else that needs fixing CLI-side for T&O
4. npm 2.x release

# Tactical Roadmap
## `npm@3`
The immediate future of npm@3's beta can be tracked via milestones tagged to it.

For release the week of 8/17:
- [v3.3.3](https://github.com/npm/npm/milestones/3.x-next) Maybe finish off the last blockers to making 3.x stable? Maybe maybe?

For release of the week of 8/24:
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
### Treat git dependencies like registry dependencies
Front-end developers accustomed to Bower expect npm to treat git and registry dependencies the same way.
- [`#3055`](https://github.com/npm/npm/issues/3055), [`#7040`](https://github.com/npm/npm/issues/7040), [`#7627`](https://github.com/npm/npm/pull/7627), [`#8725`](https://github.com/npm/npm/pull/8725): build lifecycle is applied to git dependencies before caching
- [`#3014`](https://github.com/npm/npm/issues/3014), [`#3328`](https://github.com/npm/npm/issues/3328), [`#3347`](https://github.com/npm/npm/issues/3347), [`#3442`](https://github.com/npm/npm/issues/3442), [`#3511`](https://github.com/npm/npm/issues/3511), [`#4527`](https://github.com/npm/npm/issues/4527), [`#5826`](https://github.com/npm/npm/issues/5826): semver range matching applied to git commitishes
- [`#9395`](https://github.com/npm/npm/issues/9395): Handle changes to upstream refs on conflict.
- [`#8480`](https://github.com/npm/npm/issues/8380): Bitbucket breaks because of the way that npm handles upstream auth tokens.
- [`#8055`](https://github.com/npm/npm/issues/8055): Be more intelligent about rebuilding cached git dependencies.

### Support new features on the primary npm registry
The npm registry and www teams are adding a bunch of interesting and useful new features to the registry, and the CLI is going to add features to allow users to take advantage of those features directly from the command line.
- [`#6418`](https://github.com/npm/npm/issues/6418): handle multiple (scoped) packages exporting binaries in the same name
- `npm access` / `npm team` supports editing user membership in organizations and teams, as well as granting access to packages
- `npm registry` supports configuration for multiple registries
- [`#4151`](https://github.com/npm/npm/issues/4151): `npm adduser` and `npm login` are separate commands
- [`#6804`](https://github.com/npm/npm/issues/6804): `npm info @scope` should give a more intelligible error message and not discard the error returned by the registry for something that looks like a valid scope name.

### Front-end asset installer
To be a good tool for web developers, npm needs to provide good tools for use in building web sites, but at the same time should prioritize supporting existing workflows and being agnostic about how front-end applications are bundled and deployed.
- add new install step for guaranteed flat install
- consistent and repeatable conflict resolution strategy
- hook to call out to front-end packaging tools (browserify, webpack, atomify)
- [`#9456`](https://github.com/npm/npm/issues/9456): @seldo really wants `npm clone`, which is a way to download a tarball, unpack it, and stop

### Better native module build support
npm users struggle to understand how to build native modules, and to figure out what to do when native modules fail to build.
- don't display build failures for `optionalDependencies`
- improved presentation on build failures
- remove dependency floating patches for npm for io.js
- [`#6437`](https://github.com/npm/npm/issues/6437): built-in support for precompiled dependencies
- [`#6529`](https://github.com/npm/npm/issues/6529): allow installation without invoking the native build process to support multi-platform deploys
- [`#8411`](https://github.com/npm/npm/issues/8411): don't rename gypfiles `binding.gyp` when packing
- [`#7479`](https://github.com/npm/npm/issues/7479): Document `--node-gyp`.

### `npm search` is a pile of smoldering debris
- [`#6016`](https://github.com/npm/npm/issues/6016): `npm search` blows up on resource-constrained machines

### Refinements to shrinkwrap and `bundledDependencies`
When an application is ready for deployment, or when a library with many dependencies (like Hapi) is published for downstream use, it's often useful to take more control over dependency versioning than is available when using semver ranges, even with helpful shortcuts like `^` or `~` involved.

The two ways to handle this right now are shrinkwrap and `bundledDependencies`. Both have been improved in `npm@3`, but both still have rough patches, and it's not clear where the division of responsibilities is between them.
- [`#6566`](https://github.com/npm/npm/issues/6566): shrinkwrap and `npm update` should play more nicely together.
- [`#2679`](https://github.com/npm/npm/issues/2679) [`#6801`](https://github.com/npm/npm/issues/6801): shrinkwrapping an optional dependency turns it into a required dependency.

### Refinements to `npm link` / `npm install --link` and local dependencies
Linking packages under development and local dependencies are two different ways for developers to work on multiple packages simultaneously.
- Support converting a linked module into a local module, and vice versa.

### Simplify working with `package.json`
- [`#3995`](https://github.com/npm/npm/issues/3995): add a way to manipulate dependencies from the command line
- [`#9230`](https://github.com/npm/npm/issues/): add an `npm sync` command
- [`#9270`](https://github.com/npm/npm/issues/9270): better support for custom `npm init` wizards
- [`#8315`](https://github.com/npm/npm/issues/8315): error when `bundledDependencies` is out of sync with `dependencies`.
- [`#7184`](https://github.com/npm/npm/issues/7184): `files` stanza has some nondeterministic behavior, and is also underdocumented, undertested, and underspecified.

### Integration with non-Node runtimes
npm users want to install modules that depend on locally-installed binaries that aren't Node.
- [`#7864`](https://github.com/npm/npm/issues/7864): binDependencies (for installing non-node runtimes)

### Improve npm performance
Good performance is a feature. Bad performance is a bug. The new installer in `npm@3` is doing more, and so it's even more important to ensure that npm isn't doing unnecessary work, and is doing necessary work as efficiently as possible.
- create a benchmark suite
- profile benchmark suite and use that to populate the rest of this section

### Content-addressable cache
Caching dependencies by their content hash will allow npm to be faster, consume less bandwidth, and support offline operation more naturally.
- package tarballs indexed by `shasum`
- [`#5610`](https://github.com/npm/npm/pull/5610): package metadata organized per registry
- first-class offline support for `npm install`
- add `shasum` to `npm-shrinkwrap.json` to allow shrinkwrapped installs to minimize bandwidth usage
- [`#3141`](https://github.com/npm/npm/issues/3141): cause install to error when installed package no longer matches shasum in shrinkwrap
- [`#3581`](https://github.com/npm/npm/issues/3581): Ensure that shrinkwrap file is written consistently.
- Maybe also allow users to decide which fields are included in `npm-shrinkwrap.json`, e.g. not including (or maybe even rewriting) `resolved` tarballs.

### Supportability
- [`#6744`](https://github.com/npm/npm/pull/6744): put `npm-debug.log` into the cache, instead of the current working directory
- [`#6350`](https://github.com/npm/npm/issues/6350): always write a full `npm-debug.log`
- [`#5214`](https://github.com/npm/npm/issues/5214) [`#7611`](https://github.com/npm/npm/pull/7611): `npm report` to streamline issue reporting
- [`#6756`](https://github.com/npm/npm/issues/6756): `npm doctor` for troubleshooting
- [`#6972`](https://github.com/npm/npm/issues/6972): indicate which registry an error happened against
- [`#9342`](https://github.com/npm/npm/issues/9342): add Fastly POP code and IP address to `npm ping` output
- more actionable error messages
- consistent use of error codes

### Usability assessment and UX overhaul
npm was written as a power tool for Node users. Its documentation and underlying assumptions are built around a deep well of POSIX knowledge. Its error messages presume users that are experienced Node developers. These assumptions made sense a few years ago, but as npm's audience has broadened, they've made npm harder to learn and harder to support.
- assess overall usability and populate rest of this section
- iron out the lifecycle (i.e. resolve issues with prepublish on install)
- documentation makes fewer assumptions about user knowledge of POSIX
- better information architecture in documentation
- improved `npm ping`
- [`#5999`](https://github.com/npm/npm/issues/5999): make out-of-date depdencies cause `npm outdated` to return non-zero
- [`#4564`](https://github.com/npm/npm/issues/4564): Change where globally installed modules are put on Windows to match the expectations of Windows administrators.
- [`#6582`](https://github.com/npm/npm/issues/6582): npm should at least warn when publishing and a `files` entry matches no files.
- [`#6363`](https://github.com/npm/npm/issues/6363): Local packages need refinement to be useful enough for general use.
- [`#6351`](https://github.com/npm/npm/issues/6351): Add support for `--dry-run` to `npm pack` and `npm publish`. Add output of the manifest to `npm pack -l`.
- [`#7255`](https://github.com/npm/npm/issues/7255): don't allow npm to overwrite or shadow system commands
- [`#6274`](https://github.com/npm/npm/issues/6274): remove `npm tag` in `npm@4.x`
- [`#6053`](https://github.com/npm/npm/issues/6053): `npm-exec` for the love of god, Montresor!
- [`#8316`](https://github.com/npm/npm/issues/8316): `npm ls` output is not always easy to decipher because it lacks context about where in the tree the dependency is missing
- [`#9421`](https://github.com/npm/npm/issues/9421): Nested `npm run` calls don't need to reprint the error banner for each nested invocation.
- [`#8310`](https://github.com/npm/npm/issues/8310): `--color=false`
- should stay set in `postInstall`
- Fold repeated error messages from multiple modules that are the same into a single entry with a list of modules. (Ie, engine failures when using `-rc` releases.)
- When errors are downgraded to warnings they should maintain similar messaging to `lib/utils/error-handler.js`.
- When identifying _errors_ installing modules, it would be helpful to include the full logical require path(s) of the module. (The issue this fixes: You require `a` which requires `b` which can't be installed in this version of node, but there's a newer version of `b` available that `a` needs to be updated to use. If we just report "error installing b@1.2.0" you don't know where to start. We need to report "b@1.2.0 required by a@1.3.0 required by TOP" somewhere.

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