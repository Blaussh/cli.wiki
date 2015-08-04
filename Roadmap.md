# Team focus
## For the week of 2015-08-03:
### [@othiym23](https://github.com/othiym23) / Forrest L Norvell (Twitter: [@othiym23](https://twitter.com/othiym23))
1. attend the Node.js / io.js [contributor summit](https://github.com/nodejs/summit/issues/1) at Mozilla SF Thu-Fri
3. take my hacked-up solution for not sending incorrect headers to GitHub servers and push it into a branch, and either fix it or hand it to kat to fix
4. convert PRs [`#2999`](http://github.com/npm/npm/pull/2999), [`#5610`](http://github.com/npm/npm/pull/5610), [`#6744`](http://github.com/npm/npm/pull/6744), [`#7611`](http://github.com/npm/npm/pull/7611), and [`#7627`](http://github.com/npm/npm/pull/7627) to road map items and close them out (due to staleness)
5. add section to road map for trust and provenance for packages
6. file `npm/registry-relational` (internal registry component) feature request for ability to do ad hoc reports on package.json metadata to analyze usage patterns
7. schedule an `npm@3` prepostmortem
8. file an issue to prioritize releasing `npm@1.4.29`, erroring on attempts to install scoped packages
9. negotiate a new release of Node 0.10 containing `npm@1.4.29` when it lands
10. spec out splitting apart unit / integration / integration + network tests + defining what a useful CI test suite is
11. spec out using containers to create a baseline environment for benchmarking and performance testing

### [@iarna](https://github.com/iarna) / Rebecca Turner (Twitter: [@ReBeccaOrg](https://twitter.com/ReBeccaOrg))
_([This week's focus blog post](http://re-becca.org/2015/07/my-week-of-727-at-npm/))_

1. Triaging [v3.x](https://github.com/npm/npm/issues?q=is%3Aopen+milestone%3A3.x+is%3Aissue) issues for next weeks release
2. Completing [this weeks](https://github.com/npm/npm/issues?q=is%3Aopen+milestone%3A3.x-next+is%3Aissue) issues. (This has gotten its way up to 9 items, so I may be reconsidering some of them. =D
3. File an issue on npm/issue-tracker to discuss how `npm ls` should work
4. Make an issue to track discussion of how deprecation warnings are handled


### [@zkat](https://github.com/zkat) / Kat Marchán (Twitter: [@maybekatz](https://twitter.com/maybekatz))
0. Finish up Orgs/Teams API
0. Finish up tests for [#8841](https://github.com/npm/npm/issues/8841)
0. Next 2.x release
0. Go to [WaffleJS](https://wafflejs.com/)
0. Go to Node.js contributor summit (Thursday/Friday)

# Tactical Roadmap
## `npm@3`
The immediate future of npm@3's beta can be tracked via milestones tagged to it.

For release the week of 7/27:
- [v3.2.1](https://github.com/npm/npm/milestones/3.x-next) is a bunch of smaller bug fixes. There'll be more I'm sure, plus the I fully expect [#8706](https://github.com/npm/npm/issues/8706) to carry over for a while.

For release the week of 8/3:
- [v3.2.2](https://github.com/npm/npm/milestones/3.x-next) _(to be summarized)_

## `npm@2`
The `npm@2` release series has been relatively quiet over the last few weeks as work proceeds on CLI support for the upcoming team and organization support on the primary npm registry.

# Strategic Roadmap
## Goals
- Consistency: when you run `npm install`, you'll get the same result every time, assuming your dependencies haven't changed. When you update `package.json` and push it, when your colleagues pull it down and run `npm install`, they get the same tree on disk that you did (again, assuming that no dependencies have been updated in the interim). `npm shrinkwrap` will do the same, only with stronger guarantees.
- Robustness: npm does not crash inexplicably, and when it does fail, it gives clear, actionable feedback on what went wrong and what to do next. It handles edge cases gracefully, and as much as possible, avoids surprises.
- Performance: modern webapps and the small module philosophy result in large, complicated installs. npm will perform these installs efficiently enough to be unobtrusive.

## Overview
The npm CLI team ships features when they're ready. npm is a popular open-source project, and as such has [many outstanding feature requests](https://github.com/npm/npm/labels/feature-request). The core team can't possibly get to all of them, and so this page is a distillation of what [@othiym23](https://github.com/othiym23), the team lead, believes are the most important product enhancements and pieces of technical debt to address over the next 6-18 months.

A sense of the team's tactical orientation can be seen by looking at the [`next-patch`](https://github.com/npm/npm/issues?q=is%3Aopen+is%3Aissue+label%3Anext-patch), [`next-minor`](https://github.com/npm/npm/issues?q=is%3Aopen+is%3Aissue+label%3Anext-minor), and [`next-major`](https://github.com/npm/npm/issues?q=is%3Aopen+is%3Aissue+label%3Anext-major) labels on the issue tracker. Those labels are aspirational expressions of intent, not commitments. They mean that one or more team members has agreed that those issues should be addressed as soon as is practicable. Issues are assigned to each label by likely semver impact, and not by urgency or priority.

## Areas of focus
### Treat git dependencies like registry dependencies
Front-end developers accustomed to Bower expect npm to treat git and registry dependencies the same way.
- [`#3055`](https://github.com/npm/npm/issues/3055), [`#7040`](https://github.com/npm/npm/issues/7040), [`#7627`](https://github.com/npm/npm/pull/7627), [`#8725`](https://github.com/npm/npm/pull/8725): build lifecycle is applied to git dependencies before caching
- [`#3014`](https://github.com/npm/npm/issues/3014), [`#3328`](https://github.com/npm/npm/issues/3328), [`#3347`](https://github.com/npm/npm/issues/3347), [`#3442`](https://github.com/npm/npm/issues/3442), [`#3511`](https://github.com/npm/npm/issues/3511), [`#4527`](https://github.com/npm/npm/issues/4527), [`#5826`](https://github.com/npm/npm/issues/5826): semver range matching applied to git commitishes

### Support new features on the primary npm registry
The npm registry and www teams are adding a bunch of interesting and useful new features to the registry, and the CLI is going to add features to allow users to take advantage of those features directly from the command line.
- [`#6418`](https://github.com/npm/npm/issues/6418): handle multiple (scoped) packages exporting binaries in the same name
- `npm access` / `npm team` supports editing user membership in organizations and teams, as well as granting access to packages
- `npm registry` supports configuration for multiple registries
- `npm adduser` and `npm login` are separate commands

### Front-end asset installer
To be a good tool for web developers, npm needs to provide good tools for use in building web sites, but at the same time should prioritize supporting existing workflows and being agnostic about how front-end applications are bundled and deployed.
- add new install step for guaranteed flat install
- consistent and repeatable conflict resolution strategy
- hook to call out to front-end packaging tools (browserify, webpack, atomify)

### Better native module build support
npm users struggle to understand how to build native modules, and to figure out what to do when native modules fail to build.
- don't display build failures for `optionalDependencies`
- improved presentation on build failures
- remove dependency floating patches for npm for io.js
- [`#6437`](https://github.com/npm/npm/issues/6437): built-in support for precompiled dependencies
- [`#6529`](https://github.com/npm/npm/issues/6529): allow installation without invoking the native build process to support multi-platform deploys

### Refinements to shrinkwrap
- [`#6566`](https://github.com/npm/npm/issues/6566): shrinkwrap and `npm update` should play more nicely together.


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
- package metadata organized per registry
- first-class offline support for `npm install`
- add `shasum` to `npm-shrinkwrap.json` to allow shrinkwrapped installs to minimize bandwidth usage
- [`#3581`](https://github.com/npm/npm/issues/3581): Ensure that shrinkwrap file is written consistently.
- Maybe also allow users to decide which fields are included in `npm-shrinkwrap.json`, e.g. not including (or maybe even rewriting) `resolved` tarballs.

### Usability assessment and UX overhaul
npm was written as a power tool for Node users. Its documentation and underlying assumptions are built around a deep well of POSIX knowledge. Its error messages presume users that are experienced Node developers. These assumptions made sense a few years ago, but as npm's audience has broadened, they've made npm harder to learn and harder to support.
- assess overall usability and populate rest of this section
- more actionable error messages
- consistent use of error codes
- iron out the lifecycle (i.e. resolve issues with prepublish on install)
- documentation makes fewer assumptions about user knowledge of POSIX
- better information architecture in documentation
- [#6756](https://github.com/npm/npm/issues/6756) `npm doctor` for troubleshooting
- `npm report` to streamline issue reporting
- improved `npm ping`
- [`#5999`](https://github.com/npm/npm/issues/5999): make out-of-date depdencies cause `npm outdated` to return non-zero
- [`#4564`](https://github.com/npm/npm/issues/4564): Change where globally installed modules are put on Windows to match the expectations of Windows administrators.
- [`#6582`](https://github.com/npm/npm/issues/6582): npm should at least warn when publishing and a `files` entry matches no files.
- [`#6363`](https://github.com/npm/npm/issues/6363): Local packages need refinement to be useful enough for general use.
- [`#6351`](https://github.com/npm/npm/issues/6351): Add support for `--dry-run` to `npm pack` and `npm publish. Add output of the manifest to `npm pack -l`.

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

### Rethink how `dependencies` / `devDependencies` / `optionalDependencies` / `peerDependencies` / `bundledDependencies` / `browserDependencies`  work
We have a lot of top-level sections that deal with dependency handling, which makes it difficult to deal with new dependency types and also leads to a combinatorial explosion of types (e.g. how do we handle optional `devDependencies`?) that is difficult to read and difficult to explain.
- [`#7864`](https://github.com/npm/npm/issues/7864): Support `optionalDevDependencies`.

### ES2015 module cowpaths
JavaScript almost has a standard module system. Once it has a module loader and support has landed in browsers, the JavaScript developer community will be able to consolidate on a single module syntax. The npm project has an opportunity to provide leadership here, and would be foolish not to take it.