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

1. [x] [#7699](https://github.com/npm/npm/issues/7699) ~~Fix the `npm-registry-couchapp` test failures caused by the interaction between io.js / Node.js 0.12's keep-alive agent and CouchDB. This will help get npm passing correctly on Travis.~~ (actually fixed by @smikes, thanks Sam)
2. [ ] [#5082](https://github.com/npm/npm/issues/5082): Get a handle on what's happening with `fstream`, `fstream-ignore`, `fstream-npm`, and `node-tar` to identify and fix the likely race condition that is causing npm to intermittently fail to include `index.js` on package publish for some users.

#### [@iarna](https://github.com/iarna) / Rebecca Turner (Twitter: [@ReBeccaOrg](https://twitter.com/ReBeccaOrg))

There's a lot here, PLUS, I'm in Oakland this week with the rest of the company so it may not be entirely plausible. But we'll see how much we can push through:

1. [ ] [#7774](https://github.com/npm/npm/issues/7774) Getting tests passing for `multi-stage` and `npm@3` _(ongoing)_ 
2. [x] [#5090](https://github.com/npm/npm/issues/5090) `npm install` doesn't update changed git url dependencies.
3. [x] [#6926](https://github.com/npm/npm/issues/6926) Don't run "install"/"postinstall" lifecycle scripts until after dependencies are installed. _Missing this hasn't caused any issues due to the fact that all modules are extracted installed prior to running any install/postinstall scripts. Behavior around lifecycle ordering requires more discussion._
4. [ ] [#6932](https://github.com/npm/npm/issues/6932) Make sure the multi-stage installer correctly accounts for config options. _(16/17) Need `npm install --link` handler_
5. [x] [#6934](https://github.com/npm/npm/issues/6934) Implemented linked directory semantics. _We're missing some warnings currently. Plus further discussion is needed around unbuild behavior on linked deps._
6. [ ] [#6942](https://github.com/npm/npm/issues/6942) Write action validator that checks permissions.
7. [x] Make global installs/uninstalls not waste time looking at other packages in the global tree
8. [x] Fix outstanding dedupe bugs
9. [x] [#5693](https://github.com/npm/npm/issues/5693) Not installing deps of deps from shrinkwrap
10. [x] [#5779](https://github.com/npm/npm/issues/5779) Make `npm-shrinkwrap` idempotent. This means both deep sorting AND consistent _from fields.
11. [x] Fix outstanding shrinkwrap bugs. Specifically: A) warnings during shrinkwraps left progress bar cruft on screen and B) `npm install modulename` when you had a shrinkwrap would remove any dev deps (and any other deps not in the shrinkwrap).