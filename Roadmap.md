## Overview

The npm CLI has a few large projects in the pipeline for the short to medium term:

1. `npm@3`
  1. break the install up into discrete phases ("multi-stage install"), figuring out as much about what's going to be installed before starting the actual installation process ("dependency tree realization")
  2. new installs are flat / deduped by default, but the tooling will display the _logical_ tree of how the dependencies are interrelated, not the _physical_ tree of how they're laid out on disk.
  3. ease working with shrinkwrap files
  4. progress bars!
2. npm cache rewrite
  1. make the cache content-addressable – shrinkwrap and other tools won't have to hit the network as often when installing
  2. make the cache a completely standalone API, exposed through its own package
  3. offline mode!
3. rewrite the npm test suite [[strawman plan](https://github.com/npm/npm/wiki/rewriting-npm's-tests:-a-plan-maybe)]
  1. make it possible to gauge coverage
  2. merge legacy and tap tests
  3. standardize how unit, functional, and integration tests should be written
  4. classify and split apart tests into offline and online, slow and fast tests
4. "solve the front-end tooling problem"
  * what's the path to npm working with ES6 modules?
  * how can npm solve the components problem? or otherwise shipping HTML / CSS assets in a scalable way?
  * is there a general way to handle both browser and server apps? if not, how to flexibly support browser app workflows?
  * specifically, how can npm (as a command-line tool) better support the [Angular](https://github.com/npm/npm/wiki/npm%E2%87%94Angular-brainstorming-session), Cordova, Ember, and jQuery developer communities?

The CLI team ships features when they're ready. The above is a rough guess at the order in which these features will land, although the testing rewrite will probably be spread over a long period, and the team reserves the right to pick off and implement bits and pieces of the above as needs arise.

A sense of the team's tactical orientation can be seen by looking at the [`next-patch`](https://github.com/npm/npm/issues?q=is%3Aopen+is%3Aissue+label%3Anext-patch), [`next-minor`](https://github.com/npm/npm/issues?q=is%3Aopen+is%3Aissue+label%3Anext-minor), and [`next-major`](https://github.com/npm/npm/issues?q=is%3Aopen+is%3Aissue+label%3Anext-major) labels on the issue tracker. Those labels are aspirational expressions of intent, not commitments. They mean that one or more team members has agreed that those issues should be addressed as soon as is practicable. Issues are assigned to each label by likely semver impact, and not by urgency or priority.

### team focus for the week of 2015-04-06
 
#### [@othiym23](https://github.com/othiym23) / Forrest L Norvell (Twitter: [@othiym23](https://twitter.com/othiym23))

##### supporting the release of npm private modules 

1. [ ] [#7774](https://github.com/npm/npm/issues/7774) Getting tests passing for `multi-stage` and `npm@3` _(assisting @iarna)_
2. [ ] Figuring out why some tests flap when run with tap on Node 0.8
3. [ ] Reviewing and merging pending PRs on the npm repositories
4. [ ] [#5082](https://github.com/npm/npm/issues/5082): Get a handle on what's happening with `fstream`, `fstream-ignore`, `fstream-npm`, and `node-tar` to identify and fix the likely race condition that is causing npm to intermittently fail to include `index.js` on package publish for some users.

#### [@iarna](https://github.com/iarna) / Rebecca Turner (Twitter: [@ReBeccaOrg](https://twitter.com/ReBeccaOrg))

1. [ ] [#7774](https://github.com/npm/npm/issues/7774) Getting tests passing for `multi-stage` and `npm@3` _(ongoing)_ 
  1. [x] Got node test/run.js working
2. [ ] [#6932](https://github.com/npm/npm/issues/6932) Make `npm install --link` work
3. [x] [#6942](https://github.com/npm/npm/issues/6942) Write action validator that checks permissions.
4. [x] [2b51fce](https://github.com/npm/npm/commit/2b51fce) Eliminate stray progress bar display cruft
5. [x] [844e72a](https://github.com/npm/npm/commit/844e72a) Rewrote shrinkwrap to not use `npm ls`. And other shrinkwrap improvements:
  1. [x] [999be86](https://github.com/npm/npm/commit/999be86) Don't install missing modules from the shrinkwrap when explicitly installing modules (eg `npm install foo`)
  2. [x] [19e9d6b](https://github.com/npm/npm/commit/19e9d6b) @thefourtheye gave us a fix to get fixing `test/run.js` working, which meant making the target directory if it doesn't exist when installing globally.
  3. [x] [8369df9](https://github.com/npm/npm/commit/8369df9) Update fetch-package-metadata's tarball streamer, which is used to read shrinkwraps, to support ungzipped tars and plain JS files, just like cache/tar.
6. [x] Fixes to read-package-tree's link marking:
  1. [x] [e3d3721](https://github.com/npm/read-package-tree/commit/e3d3721) Folders should only be marked as links if they're symlinked deeper than the top of the tree.
  2. [x] [38207e7](https://github.com/npm/read-package-tree/commit/38207e7) The path attribute we put on nodes should be based on the path passed in to read-package-tree, not off it's actual symlink-free name.

