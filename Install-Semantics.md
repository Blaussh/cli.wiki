This is a design document for the [multi-stage install](https://github.com/npm/npm/milestones/multi-stage%20install) project.

## Linked dependencies

*(as installed via `npm link` or manually symlinking things)*

1. `npm install`
  1. If the a symlinked dependency does not meet the package.json requirements, warn and skip it.
  2. If the a symlinked dependency's own dependencies are missing or wrong, warn and skip the changes.
2. `npm install package` *(where `package` is linked)*
  1. Remove the link and proceed with a normal install

## Shrinkwrap behaviors

1. `npm install`
  1. Without a shrinkwrap:
    * npm@2 reads package.json and installs anything missing there.
    * npm@multi, should we remove anything not in package.json?
    * npm@multi, the package list will be implicitly deduped, which would also potentially remove or move packages.
  2. With a shrinkwrap:
    * npm@2 installs only what's in the shrinkwrap. Leaves any installed modules in place.
    * npm@multi, make the tree match the shrinkwrap, removing anything not mentioned in it. Warn about differences from the package.json.
2. `npm install module`
    * Currently we install the module, if a registry name module@latest
    * npm@multi, do we upgrade/install other modules from the package.json? **No.**
    * With multi-stage and implicit deduping, this means that existing modules may move or be downgraded as a part of the install process.    
3. `npm install --save[-dev|-optional] module`
  1. Without a shrinkwrap:
    * Behave as in 2, save to package.json.
  2. With a shrinkwrap:
    * npm@2 behave as in 3.i.
    * npm@multi, behave as in 3.i, save but ALSO update npm-shrinkwrap.json.
4. `npm install --save[-dev|-optional] --save-exact module`
  1. Without a shrinkwrap:
    * npm@2, behave as in 3, but save the exact version. In the case of git deps it saves to what you specified.
    * npm@multi as in npm@2, but ALSO save SHA of source, for git deps save a git URL with the git hash of the ref.
  2. With a shrinkwrap:
    * npm@2 behave as in 4.i

Options, currently these are read from your npm config, the environment and
the command line and treated the same regardless of source unless otherwise
noted.

* `--save`
* `--save-dev`
* `--save-optional`
* `--save-exact`
* `--production`
* `--dev`
