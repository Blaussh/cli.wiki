## Release cadence

We do releases every two calendar weeks on Wednesdays.

## The npm release train

To allow for community testing (and to minimize the number of _oh oops guess we screwed that up gotta do another official release real quick_ moments), there is a delay between publishing a new version of npm and labeling it the `latest` (stable) version of npm. As part of the release process, the newly-published testing release is given a [`dist-tag`](https://docs.npmjs.com/cli/dist-tag) of `x.y-next`, where `x` and `y` are the semver-major and -minor components of that release's version.

* When critical issues are found in the `next-x` releases, a new patch release will be published and retagged as `next-x`, to be promoted to `latest` on the following release date.
* This release cadence is optimized for _consistency_ – new releases happen every two weeks, on the same day of the week. If it turns out that testers aren't getting an adequate opportunity to vet new releases, we may switch to requiring each testing release to have been published for a set interval before being promoted to an official release.

There is one supported release branch for npm:
  * [`npm@6` (`latest`)](https://github.com/npm/cli): The latest stable release.

## Release roles

Each release has a _release manager_, who is responsible for landing that release's pull requests and dependency upgrades, ensuring that the tests pass for the release branch, writing the release notes, and running through the actual release process (see below). The current release managers are the npm CLI team:

* Kat Marchán / [@zkat](https://github.com/zkat)
* Rebecca Turner / [@iarna](https://github.com/iarna)
* Audrey Eschright / [@aeschright](https://github.com/aeschright)
* Frédéric Harper / [@fharper](https://github.com/fharper)

If you're a new release manager, start by looking at the [release setup notes](https://github.com/npm/cli/wiki/Release-Setup).

## Release procedure

### Planning the release

The team meets weekly to determine what to include in that week's release, and typically covers the following outline:

1. How many of the CLI team's [in-progress pull requests](https://github.com/npm/cli/pulls) will be ready to ship this week?
2. Are there too many GitHub issues or pull requests assigned to team members?
   * [Kat Marchán](https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+assignee%3Azkat)
   * [Rebecca Turner](https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+assignee%3Aiarna)
3. On alternating release weeks:
   * Review available dependency upgrades (`npm outdated -l` against [each supported release series](https://github.com/npm/cli/wiki/LTS).
   * Review [outstanding community pull requests](https://github.com/npm/cli/pulls) against `npm/cli`.
4. Review [outstanding pull requests against npm dependencies managed by the CLI team](https://github.com/npm/cli/wiki/npm-maintained-dependencies).
5. Does the team need to release a new `npm@6` (LTS) this week?
6. What's going into this week's release?
7. What does the team want to land in next week's release?
8. Is there anything marketable in upcoming releases?
9. Update release milestones & the road map weekly focus.

### Preparing the release

Create a `release-x.y.z` branch on which to land all changes before finally releasing it to the respective target branch, so you can rebase / rewrite the branch's commits freely. Be aware that rebasing after you've started work on the release notes will mean you'll have to fix up _and check_ all the commitishes that are on the rebased branch.

npm releases alternate between upgrading npm's bundled dependencies and landing pull requests. The following steps depend on whether it's a PR or a dependency week:

All pull requests _must be reviewed_ by a member of the CLI team before being merged into the release branch. The review process is pretty flexible and straightforward, but it _must_ be followed, and if the team decides that a change isn't ready to ship, it'll be punted to the next release. A week isn't too much longer to wait (although in some rare cases, tricky patches have taken up to a few months to be included).

Once a pull request has been reviewed and :sheep:ed, there is a defined [process for merging](https://github.com/npm/cli/wiki/merging-guidelines) the PR.

If it's a dependencies-upgrade week:

* Dependency upgrades should be landed as commits on the release branch `release-next`.
* Look for outdated dependencies with `npm outdated -l`.
* Each module updated should be done as a single commit with a commit subject of `package@version`. Running `scripts/dep-update package version` will handle this for you.
* For modules we control, the body should have the PR(s) that went into this version as `PR-URL: https://github.com/npm/REPO/pull/<prnum>`. [outdated info?]

### Closing the release

By Tuesday, at the end of the CLI team's work day, all of the team members have landed the work they intend to ship in that week's release on the release branch. Ideally, everything will have been reviewed by that point, so that on release day all that's left to do is the mechanical process of cutting the release.

All PRs intended for inclusion in a release should be put into the #cli channel on npm's Slack so the team knows the PR is ready to review.

When selecting PRs to merge, use the list appropriate to the release you are preparing:

* [major](https://github.com/npm/cli/pulls?q=is%3Aopen+is%3Apr+label%3Asemver%3Amajor)
* [minor](https://github.com/npm/cli/pulls?q=is%3Aopen+is%3Apr+label%3Asemver%3Aminor)
* [patch](https://github.com/npm/cli/pulls?q=is%3Aopen+is%3Apr+label%3Asemver%3Apatch)

### Cutting the release

Wednesday is release day, and each branch's release manager follows this procedure:

1. The release manager ensures that all tests are passing for the release branch (usually `release-next` or `release-next-<n>`).
1. The release manager updates the [changelog](https://github.com/npm/cli/blob/latest/CHANGELOG.md) with salient changes for that release, calling out any breaking changes. You can get a head start on the changelog by running `scripts/gen-changelog`, which will do its machine best to generate a changelog for you and stick it at the top of `CHANGELOG.md`. It's not a very smart script though, so you'll still need to edit the result.
1. The release manager gets a CLI team member to review the release notes for content and style.
1. The release manager runs [`npm version <version>`](https://www.npmjs.org/doc/cli/npm-version.html) on the branch. If it's a new patch or minor version, it should be `X.Y.Z-next.0`. If it's a patch to an existing prerelease, increment the number. The git release tags are **[always signed](http://git-scm.com/book/en/v1/Git-Basics-Tagging#Signed-Tags) with GnuPG** by a npm core team member. (More on [setting up GPG](https://help.github.com/articles/managing-commit-signature-verification/) with Git.)
1. The release manager runs [`make publish`](https://github.com/npm/cli/blob/b6bb7461824d4dc1c0936f46bd7929b5cd597986/Makefile#L178-L183) on the branch. This:
    1. Ensures that the docs have been built correctly.
    1. Ensures that all changes and tags have been pushed to the appropriate branch on GitHub.
    1. Publishes `npm` to the registry, setting the [release tag](https://www.npmjs.org/doc/cli/npm-tag.html) to `vX.Y-next` (**not** `latest`, for reasons described above).
    1. NOTE: make sure you have github and npm write permissions!
1. The release manager runs `npm dist-tag set npm@<new-version> next` (or, `next-<n>` if doing a prerelease for a different major version line)
1. The release manager cleans up the `vX.Y-next` that was generated as part of the publish process, using `npm dist-tag rm npm vX.Y-next`.
1. From the [docs repo](https://github.com/npm/help-docs), pull down any changes that have been made to content in the docs repo and then push to trigger an automatic update of the CLI documentation :

    ```sh
    git fetch --all
    git reset --hard origin/latest
    git commit -avm "emptiness" --allow-empty
    ```
1. Enter your GPG key.

    ```sh
    git push origin +latest:deploy-staging
    git push origin +latest:deploy-production
    ```

1. Post the release notes to [Github Releases](https://github.com/npm/cli/releases). Make sure to remove extra newlines from the original, to preserve text flow in browsers.
1. Post the release notes to [npm.community #announcements](https://npm.community/c/announcements).
1. The release manager tweets about the new release!
1. Post a link on [the npmjs tumblog](http://blog.npmjs.org).

Twitter template
```text
New @npmjs release! DETAILS_ABOUT_THE_RELEASE

latest: X.X.X
next: X.X.X

Changelog: URL_FROM_COMMUNITY_POST
```

### Submitting the new `next-x` to Node.js (pre-release)

Before starting, make sure that you're working from a clone of Node.js where:

* a remote named `downstream` points at `https://github.com/nodejs/node.git`
* a remote named `npm` points at `git@github.com:npm/node.git`

Then:

1. From the npm repo, `git checkout <tag>` the tag for whichever release is `next`, i.e. '6.6.0-next.1'.
2. Run `make release`.
3. Where `x.y.z` is the version to which npm is being upgraded:
   ```sh
   cd /path/to/node
   git fetch --all && git checkout -b npm-x.y.z downstream/master
   rm -rf deps/npm
   cd deps
   tar xfz /path/to/npm/release/npm-x.y.z.tgz
   cd ..
   git add -A deps/npm && git commit -m "deps: upgrade npm to x.y.z"
   mv .gitignore gitignore
   git status # make sure nothing from npm shows up
   mv gitignore .gitignore
   # build a new copy of node, the `icu` bits are needed by the license builder
   # the path bits make sure you're using stock system components
   PATH=/sbin:/usr/sbin:/bin:/usr/bin ./configure --with-intl=small-icu --download=icu
   PATH=/sbin:/usr/sbin:/bin:/usr/bin make
   tools/license-builder.sh && git add LICENSE && git commit -m "doc: update npm LICENSE using license-builder.sh"
   git fetch --all && git rebase --whitespace=fix downstream/master
   git push npm HEAD
   ```

4. Run the tests with this new version of node with:
   ```
   PATH=/sbin:/usr/sbin:/bin:/usr/bin make test-npm
   ```
   The path bit is _especially_ important here as it ensures that there's no
   way for you to accidentally use the wrong version of node or npm to test
   with.
5. Go to [the npm fork of node](https://github.com/npm/node) and create a pull request, ensuring that the base of the PR is node/master.
6. In the body of the PR, link to the release notes for that version.

### Final merge for release

Get started by creating a pull request from `release-next` to `latest` while tagging the pre-release. Link to the changelog in the description. This makes it easy for contributors to review what will be merged in the final version.

When the release is ready to be tagged, follow the steps above. Reuse the changelog from the pre-release, making any needed updates. Remember to dist-tag both `latest` and `next`. After the finished release has been tagged, published, and added to the release list in GitHub, finish by merging the branch into `latest`. We rebase and merge to retain the individual commits.

Don't forget to post the announcement on npm.community too!

## npm's weekly cadence

* Monday: release planning
* Tuesday: land changes, close the release
* Wednesday: cut the release
* Thursday: push to Node
* Friday: cleanup

### Release planning meeting

The CLI team meets every Monday at 13:40:00 GMT-0800 / PST (GMT-0700 when US Daylight Saving Time is in effect). The meetings are private, but can be joined by interested community members on a Google Hangout by request.