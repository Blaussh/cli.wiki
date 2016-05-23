# The npm CLI road map

## Team focus

Resolving [#5082](https://github.com/npm/npm/issues/5082) has gotten sufficiently gnarly that [**@othiym23**](https://github.com/othiym23) is not contemplating doing a complete rewrite of npm's tarball packing code to no longer use [`fstream`](http://npm.im/fstream). He still intends to work with [**@TheAlphaNerd**](https://github.com/TheAlphaNerd) to ensure that regression tests are added to [`citgm`](https://github.com/nodejs/citgm) (Canary in the Gold Mine) to ensure that future Node upgrades don't break npm publishing. Should he finish that work this week (he intended to finish it last week, but several things came up), he will work on fixing several issues with npm's CI environments (both Travis and AppVeyor). Also, the team just finished a review of where we stand after (most of) the first half of 2016, so the rest of this page should get a fairly substantial reworking soon (tl;dr: there's a bunch of stuff we wanted to do that we just don't think we'll reasonably get to this year, and a bunch of other stuff that we _need_ to do to support some of the work we _will_ be able to get to, and we'll summarize that here).

[**@zkat**](https://github.com/zkat) is the release manager this week. The team has started putting one person in charge of running the release process, which means that less of the team's time is spent cutting releases overall, but does end up eating quite a bit of the time of the release manager for a given week. Kat will also continue to work on driving forward work on some changes to how npm handles login and request auth. The RFC for that has almost made it through internal review, and will be posted on the issue tracker before implementation work begins.

[**@iarna**](https://github.com/iarna) is working on a fairly involved fix to some of the CLI's link-handling code that's ended up requiring some significant changes to the code in the installer that handles how the trees are built and pruned. She's also continuing to work on the [CLI supportability / analytics project](https://github.com/npm/npm/issues/12529), which this week will entail reviewing the progress made by [**@lazywithclass**](https://github.com/lazywithclass) in getting the relevant calls to the registry implemented, as well as working with [**@chrisdickinson**](https://github.com/chrisdickinson) to see if we can work around network connections holding open a process's event loop while they're trying to connect (it's very important for metrics-reporting to not cause the CLI to hang, ever).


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
