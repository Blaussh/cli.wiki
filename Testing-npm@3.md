The test errors are coming from:
1. `npm ls` data structure changed. (I'm gonna change it back)
2. `node_modules` looks different after installs now
3. `npm install` has different output to STDOUT, as it needs to be able to indicate modules removed and moved
4. `npm.commands.install` argument list changed to just be `(args, callback)`
5. Actual bugs

Failing legacy tests (`node test/run.js`):

* Errors without even trying to start

Failing tap tests: (for ease of use, temporarily found in FAILING-TAP-TESTS in the repo)

* test/tap/add-remote-git-fake-windows.js
* test/tap/add-remote-git.js
* test/tap/builtin-config.js
* test/tap/cache-shasum-fork.js – output format changed
* test/tap/circular-dep.js
* test/tap/config-meta.js – dry-run needs docs!
* test/tap/dedupe.js – dedupe results look flatter now
* test/tap/false_name.js – module layout is different
* test/tap/gently-rm-overeager.js
* test/tap/gently-rm-symlink.js
* test/tap/ignore-install-link.js
* test/tap/ignore-shrinkwrap.js
* test/tap/install-bad-man.js
* test/tap/install-man.js
* test/tap/install-save-exact.js
* test/tap/install-save-local.js
* test/tap/install-save-prefix.js
* test/tap/install-with-dev-dep-duplicate.js – npm ls data structures changed
* test/tap/logout.js
* test/tap/ls-depth-unmet.js
* test/tap/ls-env.js
* test/tap/ls-l-depth-0.js
* test/tap/nested-extraneous.js
* test/tap/noargs-install-config-save.js
* test/tap/optional-metadep-rollback-collision.js
* test/tap/outdated-depth-deep.js
* test/tap/outdated-depth-integer.js
* test/tap/outdated-long.js
* test/tap/outdated-notarget.js
* test/tap/outdated.js
* test/tap/peer-deps-invalid.js
* test/tap/peer-deps-toplevel.js
* test/tap/peer-deps-without-package-json.js
* test/tap/peer-deps.js
* test/tap/repo.js – we upgrade gitlab and bitbucket to https like github now
* test/tap/scripts-whitespace-windows.js
* test/tap/shrinkwrap-dev-dependency.js
* test/tap/shrinkwrap-empty-deps.js
* test/tap/shrinkwrap-local-dependency.js
* test/tap/shrinkwrap-scoped-auth.js
* test/tap/shrinkwrap-shared-dev-dependency.js – broken by npm ls data change
* test/tap/sorted-package-json.js
* test/tap/uninstall-package.js
* test/tap/unpack-foreign-tarball.js
* test/tap/update-examples.js
* test/tap/update-save.js
* test/tap/url-dependencies.js

Tests for `node_modules/npm-registry-couchapp` (as run by test/tap/registry.js):

* test/01-adduser.js
* test/02-publish.js
* test/03-star.js
