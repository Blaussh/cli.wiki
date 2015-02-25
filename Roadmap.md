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
3. rewrite the npm test suite
  1. make it possible to gauge coverage
  2. merge legacy and tap tests
  3. standardize how unit, functional, and integration tests should be written
  4. classify and split apart tests into offline and online, slow and fast tests
4. "solve the front-end tooling problem"
  * what's the path to npm working with ES6 modules?
  * how can npm solve the components problem? or otherwise shipping HTML / CSS assets in a scalable way?
  * is there a general way to handle both browser and server apps? if not, how to flexibly support browser app workflows?
  * specifically, how can npm (as a command-line tool) better support the Angular, Cordova, Ember, and jQuery developer communities?