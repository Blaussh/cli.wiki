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

### team focus for the week of 2015-04-27
 
#### [@othiym23](https://github.com/othiym23) / Forrest L Norvell (Twitter: [@othiym23](https://twitter.com/othiym23))

1. [ ] [#7774](https://github.com/npm/npm/issues/7774) Getting tests passing for `multi-stage` and `npm@3` _(on point this week)_
2. [ ] Meeting with [@stefanpenner](https://github.com/stefanpenner) to discuss [`ember-cli`](http://npm.im/ember-cli) coördination
3. [ ] Reviewing and merging pending PRs on the npm repositories

#### [@iarna](https://github.com/iarna) / Rebecca Turner (Twitter: [@ReBeccaOrg](https://twitter.com/ReBeccaOrg))

This week, [@othiym23](https://github.com/othiym23) and I are swapping our focuses. He's gonna dig into the `multi-stage` test suite and I'm gonna dig into outstanding git issues and handling pull requests.

1. [ ] I'm working through the various high priority [git issues](https://github.com/npm/npm/issues?utf8=%E2%9C%93&q=is%3Aopen+is%3Aissue+label%3Agit+label%3Anext-patch)– I've not dug in detail yet so I'm not sure how many we'll get fixed this week. But *some* of them.
  1. [ ] [#7202](https://github.com/npm/npm/issues/7202) Race conditions w/ multiple git deps pointing at the same repo but with different committishes. *Fixed and test in progress.*
  2. [x] [#7994](https://github.com/npm/npm/issues/7994) Upon reflection, was actually behaving as intended.
2. [ ] Meeting with @stefanpenner to discuss `ember-cli` coordination
3. [ ] Manage [pull requests](https://github.com/npm/npm/pulls), which basically involves reviewing and getting pull requests into a shape we can accept them. Plus the purely mechanical act of merging them. 😜