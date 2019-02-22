The following modules are required, bundled and maintained by npm:

* [bin-links](https://github.com/npm/bin-links): .bin/ script linker.
* [copy-concurrently](https://github.com/npm/copy-concurrently): Promises of copies of files, directories and symlinks, with concurrency controls and win32 junction fallback.
* [dezalgo](https://github.com/npm/dezalgo): async insanity.
* [find-npm-prefix](https://github.com/npm/find-npm-prefix): Find the npm project directory associated with for a given directory.
* [fs-vacuum](https://github.com/npm/fs-vacuum): Remove empty branches in a directory tree.
* [fs-write-stream-atomic](https://github.com/npm/fs-write-stream-atomic): Like `fs.createWriteStream(...)`, but atomic.
* [gauge](https://github.com/iarna/gauge): A terminal based horizontal guage aka, a progress bar.
* [hosted-git-info](https://github.com/npm/hosted-git-info): Provides metadata and conversions from repository urls for Github, Bitbucket and Gitlab.
* [ignore-walk](https://github.com/isaacs/ignore-walk): Nested/recursive `.gitignore`/`.npmignore` parsing and filtering.
* [inflight](https://github.com/isaacs/inflight): Add callbacks to requests in flight to avoid async duplication.
* [init-package-json](https://github.com/isaacs/init-package-json): A node module to get your node module started.
* [lockfile](https://github.com/isaacs/lockfile): A very polite lock file utility, which endeavors to not litter, and to wait patiently for others.
* [node-which](https://github.com/npm/node-which): Like which(1) unix command. Find the first instance of an executable in the PATH.
* [nopt](https://github.com/isaacs/nopt): Node.js/npm Option Parsing.
* [normalize-git-url](https://github.com/npm/normalize-git-url): turn a Git URL into its canonical form.
* [normalize-package-data](https://github.com/npm/normalize-package-data): normalizes package metadata, typically found in package.json file.
* [npm-bundled](https://github.com/npm/npm-bundled): Run this in a node package, and it'll tell you which things in node_modules are bundledDependencies, or transitive dependencies of bundled dependencies.
* [npm-cache-filename](https://github.com/npm/npm-cache-filename): Given a cache folder and url, return the appropriate cache folder.
* [npm-install-checks](https://github.com/npm/npm-install-checks): Contains checks that npm runs during the installation.
* [npm-lifecycle](https://github.com/npm/lifecycle): npm lifecycle script runner
* [npm-package-arg](https://github.com/npm/npm-package-arg): Parse the things that can be arguments to `npm install`.
* [npm-packlist](https://github.com/npm/npm-packlist): Walk through a folder and figure out what goes in an npm package.
* [npm-profile](https://github.com/npm/npm-profile): Make changes to your npmjs.com profile via cli or library.
* [npm-registry-client](https://github.com/isaacs/npm-registry-client): handling all the caching and HTTP calls to the registry.
* [npm-user-validate](https://github.com/npm/npm-user-validate): user validation.
* [npmlog](https://github.com/npm/npmlog): The logger that npm uses.
* [osenv](https://github.com/npm/osenv): Look up environment settings specific to different operating systems.
* [read-cmd-shim](https://github.com/npm/read-cmd-shim): Read the path a cmd-shim is pointing at. Acts like fs.readlink but for cmd-shims.
* [read-installed](https://github.com/npm/read-installed): Read all the installed packages in a folder, and return a tree structure with all the data.
* [read-package-json](https://github.com/npm/read-package-json): The thing npm uses to read package.json files with semantics and defaults and validation and stuff.
* [read-package-tree](https://github.com/npm/read-package-tree): Read the contents of node_modules.
* [semver](https://github.com/npm/node-semver): The semver parser for node.
* [slide](https://github.com/npm/slide-flow-control): A flow control library that fits in a slideshow.
* [tar](https://github.com/npm/node-tar): tar for node.
* [uid-number](https://github.com/npm/uid-number): Convert a username/group name to a uid/gid number.
* [unique-filename](https://github.com/npm/unique-filename): Generate a unique filename for use in temporary directories or caches.
* [validate-npm-package-name](https://github.com/npm/validate-npm-package-name): Check if the given string is an acceptable npm package name.
* [wrappy](https://github.com/npm/wrappy): Callback wrapping utility.
* [write-file-atomic](https://github.com/iarna/write-file-atomic): Write files in an atomic fashion w/configurable ownership.

The following modules are required, bundled with npm and maintained by npm employees:

* [abbrev](https://github.com/isaacs/abbrev-js): Like ruby's Abbrev module.
* [aproba](https://github.com/iarna/aproba): Rediculously light-weight function argument validator.
* [cacache](https://github.com/zkat/cacache): Manage local key and content address caches
* [chownr](https://github.com/isaacs/chownr): Like `chown -R`.
* [cipm](https://github.com/zkat/cipm): Standalone ci-oriented package installer for npm projects.
* [has-unicode](https://github.com/iarna/has-unicode): Try to guess if your terminal supports unicode.
* [inherits](https://github.com/isaacs/inherits): Easy simple tiny inheritance in JavaScript.
* [ini](https://github.com/isaacs/ini): An ini parser/serializer in JavaScript.
* [make-fetch-happen](https://github.com/zkat/make-fetch-happen): Wraps node-fetch-npm with additional features node-fetch doesn't intend to include, including HTTP Cache support, request pooling, proxies, retries, and more.
* [my-precious](https://github.com/zkat/my-precious): A local package archive.
* [node-glob](https://github.com/isaacs/node-glob): Glob functionality for node.js.
* [node-graceful-fs](https://github.com/isaacs/node-graceful-fs): fs with incremental backoff on EMFILE.
* [npx](https://github.com/zkat/npx): Execute npm package binaries.
* [once](https://github.com/isaacs/once): Run a function exactly one time.
* [pacote](https://github.com/zkat/pacote): Programmatic npm package and metadata downloader.
* [read](https://github.com/npm/read): read(1) for node.
* [rimraf](https://github.com/isaacs/rimraf): A `rm -rf` util for nodejs.
* [ssri](https://github.com/zkat/ssri): Standard Subresource Integrity library for Node.js.


The following modules are dev dependencies that are maintained by npm:

* [npm-registry-couchapp](https://github.com/npm/npm-registry-couchapp): couchapp bits of the registry.
* [npm-registry-mock](https://github.com/npm/npm-registry-mock): Mock the npm registry.

The following modules are dev dependencies and are maintained by npm employees:

* [tap](https://github.com/tapjs/node-tap): Test Anything Protocol tools for node.
* [tacks](https://github.com/iarna/tacks): Generate fixture modules from folders.
* [require-inject](https://github.com/iarna/require-inject): A simple mock injector compatible needing no instrumentation in the libraries being tested.
