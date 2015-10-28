# The npm CLI road map

## Team focus for the week of 2015-10-19

### [@othiym23](https://github.com/othiym23) / Forrest L Norvell (Twitter: [@othiym23](https://twitter.com/othiym23))

1. `npm@1.4.29`: The "cannot install `reactjs/reactivex` for `angular-2`" issues were a tipping point for me.
2. administrivia: Get through everything assigned to me in Worktime.
3. road map: Work on making this page closer to a live tool.

### [@iarna](https://github.com/iarna) / Rebecca Turner (Twitter: [@ReBeccaOrg](https://twitter.com/ReBeccaOrg))

1. [#3310](https://github.com/nodejs/node/pull/3310) [#9982](https://github.com/npm/npm/pull/9982) Ongoing npm@3 in node stuff
2. [#9703](https://github.com/npm/npm/issues/9703) Bugs: Shrinkwrap not doing the right thing
3. [#9929](https://github.com/npm/npm/pull/9929) Upgrades refactor: Figure out whats up with inconsistent travis results
4. Working on my Nodevember talk on how the installer works and where its complicated.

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

## `npm@3`

For release the week of 10/19:

-  [v3.3.9](https://github.com/npm/npm/milestones/next-3) A couple of
  shrinkwrap related fixes, and a revision to how module updates are
  implemented internally to produce more consistent results.

For release of the week of 10/26:

-  [v3.3.10](https://github.com/npm/npm/milestones/next-next-3) TBD

## `npm@2`

The `npm@2` release series has been relatively quiet over the last few weeks as
work proceeds on CLI support for the upcoming team and organization support on
the primary npm registry.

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
1. Transactional installs.