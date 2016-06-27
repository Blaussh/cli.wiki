This is a design document for the [multi-stage install](https://github.com/npm/npm/milestones/multi-stage%20install) project.

## Package equivalency

When the installer is determining of the package currently on disk is the same as the one it wants to install, it looks for the `dist` section of the package.json, which on packages created by `npm pack` will contain a shasum.

1. If the shasums differ then the packages aren't the same.
2. If one HAS a shasum and the other DOESN'T, then they're considered different.
3. If NEITHER has a shasum then the versions are compared, if they aren't the same then the packages are different.

Potential concerns:

Number 2 could cause a package to always appear out of date if the act of installing a package without a dist section results in it getting one. This may be the case if the cache essentially runs `npm pack` on the contents of the install source.
In the number 3 case, we might arguably say that the two versions should always be considered different. This would imply that the existing number 2 behavior is correct.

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
    * npm@multi, make the tree match the shrinkwrap, removing anything not mentioned in it, changing versions to match the shrinkwrap and installing modules as appropriate. Warn about differences from the package.json.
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

## Local Specifiers

Local specifiers (that is, packages installed from local folders or files)
were added at the very end of the 2.x alpha/beta cycle, but at their interaction
with other features was not comphrensively documented.

### When installing from a command line argument:

* **v2** Resolve relative to CWD.
* **v3** Resolve relative to module root. _This is a bug, v2 behavior will be restored._

### When installing from a `package.json`:

* **v2, v3** Relative to module root

### When installing from a `npm-shrinkwrap.json`'s `resolved` or `from`:

* **v2** (and < 3.9.0) Relative to the `npm-shrinkwrap.json`.
* **v3** (>= 3.9.0) Relative to containing module's root
  _This is a bug, v2 behavior will be restored._

### When saving to `package.json`:

* **v2** `file:` relative to the `package.json`.<br>
  _Bug: When cwd != the `package.json` path, saves a **non-file-type specifier**._
* **v3** If path is under the `package.json` path, `file:` relative to the
  `package.json`, otherwise absolute `file:` URL.
* **NEW** Absolute versus relative should follow the command line.  If you
  used an absolute path it should save an absolute path.  If you used a
  relative path, it should save a relative path.

### When saving to `npm-shrinkwrap.json` the `from` property is:

* **v2, v3** A raw relative path, eg `../example`

### When saving to `npm-shrinkwrap.json` the `resolved` property is:

* **v2, v3** A `file:` URL with a relative path, eg `file:../example`
