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

### team focus for the week of 2015-05-04
 
#### [@othiym23](https://github.com/othiym23) / Forrest L Norvell (Twitter: [@othiym23](https://twitter.com/othiym23))

1. [ ] [#8163](https://github.com/npm/npm/issues/8163) Remove npm's reliance on `delete` working on URL objects.
2. [ ] [#8138](https://github.com/npm/npm/issues/8138) Make multi-stage work better with `ember-cli`-generated trees.
3. [ ] [#7774](https://github.com/npm/npm/issues/7774) Getting tests passing for `multi-stage` and `npm@3`

#### [@iarna](https://github.com/iarna) / Rebecca Turner (Twitter: [@ReBeccaOrg](https://twitter.com/ReBeccaOrg))

1. [ ] [#7774](https://github.com/npm/npm/issues/7774) Getting tests passing for multi-stage and npm@3
2. [ ] [#8055](https://github.com/npm/npm/issues/8055) [#8052](https://github.com/npm/npm/issues/8052) Isolating git support in npm and making update and outdated checking work well– I started this last week and will be making a separate github repo for it shortly. It will likely be shelved after Monday, while I work on tests in multi-stage.

