# The npm CLI road map

## Team focus for the week of 2015-09-14

### [@othiym23](https://github.com/othiym23) / Forrest L Norvell (Twitter: [@othiym23](https://twitter.com/othiym23))

1.  Bootstrap the `next` and `later` sections of the tactical roadmap.
2.  Update npm's [release process](https://github.com/npm/npm/wiki/Release-Process) to reflect what
    the team is actually doing.
3.  Break this road map into smaller pieces.
4.  More banging on Travis (I'd love to get tests passing reliably for at least
    npm).

### [@iarna](https://github.com/iarna) / Rebecca Turner (Twitter: [@ReBeccaOrg](https://twitter.com/ReBeccaOrg))

Previously completed…

1. [#9285](https://github.com/npm/npm/issues/9285) Make misc cruft in your node_modules not cause npm@3 to error out.
2. [#9480](https://github.com/npm/npm/pull/9480) Merged pull request for better error messages when a dependency URL is invalid.
3. [#9585](https://github.com/npm/npm/pull/9585) Prepared a pull request of updates for the week

For the remainder of the week:

1. Promote 3.3.3 to npm stable!! Probably almost surely!
2. Put together a project plan, or at least, notes that will lead to a project plan for a UX overhaul of the CLI.
3. Create anew a starter perf project for npm. This was previously lost in a poorly thought out `git clean`, but this time, THIS TIME, it will exist as an independent repo to make testing different versions easier.
3. Create a roadmap item for refactoring the installer to take its configuration (3.7 on the roadmap) and tie it back to [#8725](https://github.com/npm/npm/pull/8725).

### [@zkat](https://github.com/zkat) / Kat Marchán (Twitter: [@maybekatz](https://twitter.com/maybekatz))

1.  Work on [NodeFest Tokyo](http://nodefest.jp/2015/) and [play.node](http://nodeconf.kr) talk.
2.  Address security issue
3.  [#9443](https://github.com/npm/npm/pull/9443) write tests for `npm it` command
4.  start poking at rearchitecting `npm-registry-client` and related systems

# Tactical Roadmap

npm is currently supporting two release series. `npm@2` is the current stable
release series, and will be supported for the Node 0.12 and 4 (maybe: read on)
LTS releases. `npm@3` is nearing the end of its beta test, and the current goal
for the CLI team is to include it in Node 5 (and, if the timing lines up, Node
4).

## `npm@2`

The `npm@2` release series has been relatively quiet over the last few weeks as
work proceeds on CLI support for the upcoming team and organization support on
the primary npm registry.

## `npm@3`

The immediate future of npm@3's beta can be tracked via milestones tagged to it.

For release the week of 9/14:

-  [v3.3.4](https://github.com/npm/npm/milestones/3.x-next) A couple of small quality of life patches

For release of the week of 9/21:

-  [v3.3.5](https://github.com/npm/npm/milestones/3.x-next-next) Probably new exciting bug reports as we promote npm@3 forward!

# Strategic Roadmap

## Goals

- Consistency: when you run `npm install`, you'll get the same result every
  time, assuming your dependencies haven't changed. When you update
  `package.json` and push it, when your colleagues pull it down and run `npm
  install`, they get the same tree on disk that you did (again, assuming that
  no dependencies have been updated in the interim). `npm shrinkwrap` will do
  the same, only with stronger guarantees.
- Robustness: npm does not crash inexplicably, and when it does fail, it gives
  clear, actionable feedback on what went wrong and what to do next. It handles
  edge cases gracefully, and as much as possible, avoids surprises.
- Performance: modern webapps and the small module philosophy result in large,
  complicated installs. npm will perform these installs efficiently enough to
  be unobtrusive.

## Overview

The npm CLI team ships features when they're ready. npm is a popular
open-source project, and as such has [many outstanding feature
requests](https://github.com/npm/npm/labels/feature-request). The core team
can't possibly get to all of them, and so this page is a distillation of what
[@othiym23](https://github.com/othiym23), the team lead, believes are the most
important product enhancements and pieces of technical debt to address over the
next 6-18 months.

## Areas of focus

### 1. npm for front-end developers

1.  <a name="treat-git-dependencies-like-registry-dependencies" href="Roadmap-area-of-focus:-git">Treat git dependencies like registry dependencies.</a>
1.  <a name="front-end-asset-installer"></a>[[Front-end asset installer.|Roadmap-area-of-focus:-browser-dependencies]]
1.  <a name="es2015-module-cowpaths"></a>[[Support the new ECMAScript module system.|Roadmap-area-of-focus:-es-modules]]

### 2. Platform integration

1.  <a name="better-native-module-build-support"></a>[[Better native module build support.|Roadmap-area-of-focus:-native-modules]]
1.  <a name="integration-with-non-node-runtimes"></a>[[Integration with non-Node runtimes.|Roadmap-area-of-focus:-non-node]]
1.  <a name="improved-windows-integration"></a>[[Continue to improve npm on Windows.|Roadmap-area-of-focus:-windows]]
1. Node LTS

### 3. Architecture, user experience, and design

1. <a name="usability-assessment-and-ux-overhaul"></a>[[Assess npm's usability and overhaul its user experience.|Roadmap-area-of-focus:-ux]]
1. <a name="refinements-to-shrinkwrap-and-bundleddependencies"></a>[[Refinements to shrinkwrap and `bundledDependencies`.|Roadmap-area-of-focus:-bundling]]
1. <a name="refinements-to-npm-link--npm-install---link-and-local-dependencies"></a>[[Refinements to `npm link` / `npm install --link` and local dependencies.|Roadmap-area-of-focus:-link]]
1. <a name="simplify-working-with-packagejson"></a>[[Simplify working with `package.json`.|Roadmap-area-of-focus:-package-json]]
1. <a name="trust-and-provenance"></a>[[Package trust and provenance.|Roadmap-area-of-focus:-trust]]
1. <a name="linting"></a>[[Check packages for lint.|Roadmap-area-of-focus:-lint]]
1. <a name="decomposed-and-decoupled-internal-apis"></a>[[Decouple and decompose npm's internal APIs into standalone packages.|Roadmap-area-of-focus:-api]]
1. <a name="rethink-how-dependencies--devdependencies--optionaldependencies--peerdependencies--bundleddependencies--browserdependencies--work"></a>[[Rethink how `dependencies` / `devDependencies` / `optionalDependencies` / `peerDependencies` / `bundledDependencies` / `browserDependencies`  work.|Roadmap-area-of-focus:-dependency-hell]]

### 4. Maintenance, internals, and technical debt

1.  Get `npm@3` out the door.
1.  <a name="content-addressable-cache"></a>[[Rewrite npm's cache to be content-addressable.|Roadmap-area-of-focus:-cache]]
1.  <a name="support-new-features-on-the-primary-npm-registry"></a>[[Support new features on the primary npm registry.|Roadmap-area-of-focus:-registry]]
1.  <a name="npm-search-is-a-pile-of-smoldering-debris"></a>[[`npm search` is a pile of smoldering debris.|Roadmap-area-of-focus:-search]]
1.  <a name="improve-npm-performance"></a>[[Improve npm's performance.|Roadmap-area-of-focus:-performance]]
1.  <a name="supportability"></a>[[Improve supportability.|Roadmap-area-of-focus:-supportability]]
1.  <a name="revamped-test-suite"></a>[[Simplify and consolidate npm's tests.|Roadmap-area-of-focus:-tests]]
1.  <a name="footguns"></a>[[Footguns.|Roadmap-area-of-focus:-footguns]]
1.  <a name="significant-defects"></a>[[Big bugs.|Roadmap-area-of-focus:-big-bugs]]
