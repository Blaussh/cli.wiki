The single biggest point of breakage in tests is the change in the install program level interface. It now takes the same arguments as every other command, `(args, callback)`. These errors now produce a type error, like so:

```
not ok 1 Error: Argument #1: Expected array but got string
  ---
    type:    Error
    message: |
      Argument #1: Expected array but got string
    code:    EINVALIDTYPE
    errno:   ~
    file:    /Users/rebecca/code/npm/lib/install.js
    line:    154
    column:  3
```

Currently broken:

* Legacy tests: `node test/run.js` – errors without even starting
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