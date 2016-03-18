
## npm's Long Term Support (LTS) policy

The npm CLI project needs the ability to make big changes to the CLI. An example is `npm@3`, which featured a substantial rewrite of the CLI's installer. The primary purpose of that rewrite was to make it easier to maintain the installer, but it also changed how trees are laid out on disk and how the installer runs, in ways both large and small. Experience has taught the team that it's a certainty that any change to how package trees are built and installed will break workflows that npm users are relying on in production.

Therefore, npm has adopted a long term support policy where the team will support multiple major versions of npm simultaneously. This gives developers a chance to migrate to new CLI behavior on their own schedule. Also, it better supports production use of npm in large organizations, where large and complicated operational environments may rule out changes to the install algorithm, but there's still a requirement for critical bug fixes and security patches.

There is a [`dist-tag`](https://docs.npmjs.com/cli/dist-tag) for the version of npm LTS included with the latest Node.js LTS release(s). It's called, unsurprisingly, `lts`.

### LTS policy

Unlike the elaborate  [Node.js LTS policy](https://github.com/nodejs/LTS), npm's can be stated pretty simply:

1. An npm LTS release  _will not include breaking changes_. If it's necessary to handle a security flaw by making breaking changes, the current LTS release series will be terminated, and whichever version includes the breaking change will become the new LTS release series.
2. The CLI team is small enough that we can't afford to support more than a couple release lines simultaneously. For the time being, that means that the team supports two branches, [`npm@master`](https://github.com/npm/npm/tree/master) and [`npm@lts`](https://github.com/npm/npm/tree/lts). Both use the same [npm release process](https://github.com/npm/npm/wiki/Release-Process), with the team deciding on a weekly basis whether an LTS release is needed that week.
3. While both the Node.js and npm CLI projects have LTS policies, it's best to think of them as being mostly independent. In particular, unlike Node.js's LTS policy, the CLI team has no intention to release new major versions on any particular schedule.

  This may mean that Node and npm end up in a situation where there are multiple major versions of npm in multiple LTS release lines for Node.js. If this happens, the CLI team will work with the Node.js LTS working group to figure out how to best allocate resources to ensure everybody's needs are met. This may or may not entail upgrading across major versions of npm within a Node.js release line, or it may entail the creation of a separate group of maintainers to support any extra release lines that result from this.
4. It's up to the LTS maintainers to decide what's in scope for inclusion in an npm LTS release. Security fixes and changes made to support optimal operation with the registry will be included as a matter of course. Documentation changes and patch or minor dependency updates will be landed without discussion. Functionality changes that meet the [semver rules for minor updates](http://semver.org/#spec-item-7) will be included, when the sense of the team is that it makes sense (part of that is verifying that changes are unlikely to break existing build / CI workflows). Significant changes to the functioning or architecture of the CLI will most likely be ruled out of scope.
5. Unless otherwise requested, all community patches should be made against `master` instead of an LTS branch.
6. New LTS releases are passed downstream to the Node.js project as documented in the [release process](https://github.com/npm/npm/wiki/Release-Process#submitting-the-new-latest-x-to-nodejs). Once the PR has been handed off to the Node Build and Release working groups, its eventual inclusion with Node will be managed by Node's maintainers.
7. While this hasn't been completely nailed down yet, the lifetime of an npm LTS series is at least partially tied to the lifetime of the Node.js LTS releases that include it. As with #3 above, this may lead to a situation where the responsibility for maintaining multiple release series is shared in some way between the Node.js and npm projects, we'll figure that out when we get there.

Questions or requests to change this policy should be filed as [issues](https://github.com/npm/npm/issues) on the npm CLI repo, so the discussion can be tracked in one place.
