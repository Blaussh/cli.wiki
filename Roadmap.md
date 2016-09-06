# The npm CLI road map

## Team focus

The next CLI release will be this Thursday, September 8th, in keeping with the CLI team's current _monthly_ release cadence. There will be one more release on this cadence (which will probably end up being `npm@4`) before the team assesses whether the overhead saved by reducing the release frequency is worth the extra time required to get new fixes, features, and community contributions out to the community. If this week's `npm@3` release looks good, it will probably be downstreamed to the Node.js project for inclusion in Node.js 6 / LTS and Node.js 7, which should be released shortly. (Both of the two most recent releases have had various issues which make them unsuitable for inclusion in Node.js, in the judgment of the CLI team.)

For this release, [**@zkat**](https://github.com/zkat) has been working on completing [**@aredridel**](https://github.com/aredridel)'s implementation of streaming search, in [#13746](https://github.com/npm/npm/pull/13746). Aria and Kat's approach trades speed and sorting time for making search _much_ less memory-intensive (and therefore feasible with the current regstry). npm, Inc. intends to provide an improved API for search for both the CLI and the web site, but while that work is scoped, it's not yet scheduled. That means that this solution may be around for a while, so kicking the tires in the next testing release will be very helpful.

[**@iarna**](https://github.com/iarna) has been continuing her work of improving the robustness and consistency of the CLI's shrinkwrapping functionality. We are committed to providing a consistent, reliable experience for users of shrinkwrap in `npm@3`, and as time and the code bases permit, backporting that to `npm@2`. The goal of this work is to provide a reliable version of the current shrinkwrap functionality, to provide a stable base for more substantial revisions of how shrinkwrap works in the future.

As `npm@4` is visible on the horizon now, the team needs to assess how best to support the various Node LTS versions. Unfortunately (for us), it appears that we're going to be in a situation where the npm under active development isn't in a stable or LTS Node.js release series, while at the same time being obligated to support both `npm@2` and `npm@3` for various Node.js LTS release lines. This may lead to us being more stringent about the patches landed for `npm@2` – in all likelihood, this means that _only_ severe crashers or security flaws will be addressed in `npm@2`. `npm@3` is now reliable enough that all developers should feel confident in upgrading to it for their own use; the CLI team is committed to ensuring that users of Node LTS have a high-quality install experience, but new feature and user experience will no longer be ported back to `npm@2` once `npm@4` is released.

# Tactical Roadmap

npm is currently supporting two release series. `npm@3` is the current stable release series, and is included with Node.js 5. `npm@2` is the legacy / long-term support release series, and will be supported for the Node.js 0.10, 0.12 and 4 LTS releases.

The CLI team is currently forecasting that `npm@4` will be released sometime in the first half of 2016. It shouldn't be as large or disruptive a release as `npm@3`, being mostly intended to include a few small changes that are nonetheless breaking.

## Pull Requests

Each Monday or Tuesday someone from the team will review all of the outstanding pull requests. Any that are ready to go will be schedule for either that week or the following one. Below you can see what's currently planned.

## `npm@3`

For release this week:

-  [PRs](https://github.com/npm/npm/pulls?utf8=✓&q=is%3Apr+is%3Aopen+milestone%3Anext+label%3Amerge-to-latest)

For release next week:

-  [PRs](https://github.com/npm/npm/pulls?utf8=✓&q=is%3Apr+is%3Aopen+milestone%3Anext-next+label%3Amerge-to-latest)

## `npm@2`

For release this week:

-  [PRs](https://github.com/npm/npm/pulls?utf8=✓&q=is%3Apr+is%3Aopen+milestone%3Anext+label%3Amerge-to-lts)

For release next week:

-  [PRs](https://github.com/npm/npm/pulls?utf8=✓&q=is%3Apr+is%3Aopen+milestone%3Anext-next+label%3Amerge-to-lts)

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
