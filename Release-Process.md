This process was originally requested in [#5852](https://github.com/npm/npm/issues/5852), which has a discussion that will be interesting to anybody reading this page.

If you've never done a release you may want to start by looking at [Release Setup](https://github.com/npm/npm/wiki/Release-Setup).

## Before the release

_WEDNESDAY_

0. Create (or reuse) a `2.x-release` or `3.x-release` branch to merge all changes into before finally releasing it to the respective target branch (so you can rebase/rewrite/etc in a safe sandbox)
1. Review the [open pull requests](https://github.com/npm/npm/pulls) on npm. Those pull requests have their own [review process](https://github.com/npm/npm/wiki/code-review-process). Our goal is to not let any PRs go for more than a week or two without some kind of feedback on next steps. If some are ready, see the [merging guidelines](https://github.com/npm/npm/wiki/merging-guidelines) on how we approach that.
2. Review the [open pull requests](https://github.com/npm/npm/wiki/npm-maintained-dependencies) on the packages that feed into npm, and merge any that are ready to go.
3. Look for outdated dependencies with `npm outdated`. Each module updated should be done as a single commit with a commit subject of `package@version`. For modules we control, the body should have the PR(s) that went into this version as `PR-URL: https://github.com/npm/REPO/pull/<prnum>`.

## Release process

_THURSDAY_

npm has a weekly release schedule. The release managers publish new releases every Thursday, and follow this procedure for each active branch of npm:

1. The release manager ensures that all tests are passing for the release branch. *(TBD: CI should take care of this for us.)*
2. The release manager updates the [changelog](https://github.com/npm/npm/blob/master/CHANGELOG.md) with salient changes for that release, calling out any breaking changes.
0. The release manager merges all the changes into the respective target branch, from the release branch.
3. The release manager runs [`npm version minor` or `npm version patch`](https://www.npmjs.org/doc/cli/npm-version.html) on the branch. The git release tags are **[always signed](http://git-scm.com/book/en/v1/Git-Basics-Tagging#Signed-Tags) with GnuPG** by a npm core team member.
4. The release manager runs [`make publish`](https://github.com/npm/npm/blob/b6bb7461824d4dc1c0936f46bd7929b5cd597986/Makefile#L178-L183) on the branch. This:
    1. Ensures that the docs have been built correctly.
    2. Ensures that all changes and tags have been pushed to the appropriate branch on GitHub.
    3. Publishes `npm` to the registry, setting the [release tag](https://www.npmjs.org/doc/cli/npm-tag.html) to `vX.Y-next` (**not** `latest`, for reasons described below).
5. The release manager cuts and pastes the release notes to the tag notes for the release at <https://github.com/npm/npm/releases>. The box that indicates this is a pre-release version should be _checked_.
6. The release manager edits the previous release(s) that were on testing, _unchecking_ the pre-release checkbox.
6. The release manager runs `npm dist-tag ls` to find out what the current version of `npm@next` is, and uses `npm dist-tag set` to set that version to be `latest`.
7. The release manager runs `npm dist-tag set npm@<version> next`, where `<version>` is the version that was just published.
8. The release manager cleans up the `vX.Y-next` that was generated as part of the publish process, using `npm dist-tag rm npm vX.Y-next`.
9. From the [docs repo](https://github.com/npm/docs), pull down any changes that have been made to content in the docs repo and then push to trigger an automatic update of the CLI documentation :

    ```sh
    git fetch --all
    git reset --hard origin/master
    git push origin +master:deploy-staging
    git push origin +master:deploy-production
    ```

    If you get dissed with an "Everything up-to-date" message, make an empty commit and push again:

    ```sh
    git commit -avm "emptiness" --allow-empty
    ```

10. The release manager tweets about the new release!

## Update the milestones

_FRIDAY_

1. Rename the _`x`.x-next_ milestone to the actual version number released
2. Rename the _`x`.x-next-next_ milestone to _`x`.x-next_
3. Create a new _`x`.x-next-next_ milestone with a due date two weeks out
4. Go into this week's milestone and close and thank all of the issues / prs that landed this week. Move any that didn't land into the _`x`.x-next_ milestone
5. Go to the [milestones](https://github.com/npm/npm/milestones) screen and close the now fully completed milestone for this week.

## upstreaming the releases to Node.js and io.js

_FRIDAY_

### for Node.js

Before starting, make sure that you're working from a clone of Node.js where:

* a remote named `upstream` points at `https://github.com/joyent/node.git`
* a remote named `npm` points at `git@github.com:npm/node.git`

Then:

1. From the npm repo, `git checkout <tag>` the tag for whichever release is `latest` (_not_ `next`).
2. Run `make release`.
3. Where `x.y.z` is the version to which npm is being upgraded, run:

   ```sh
   cd /path/to/nodejs
   git checkout v0.12 && git fetch --all && git merge --ff-only upstream/v0.12
   git checkout -b npm-x.y.z
   rm -rf deps/npm
   cd deps
   tar xfz /path/to/npm/release/npm-x.y.z.tgz
   cd ..
   git add -A deps/npm && git commit -m "deps: upgrade to npm x.y.z"
   git fetch --all && git rebase --whitespace=fix upstream/v0.12
   git push npm npm-x.y.z
   ```

4. Run `./configure && make test-npm` and ensure that all of npm's tests continue to pass with the new version of npm.
5. Go to [the npm fork of node](https://github.com/npm/node) and create a pull request, ensuring that the base of the PR is nodejs/v0.12 (_not_ whatever it suggests as the default).
6. In the body of the PR, link to the release notes for that version. If more than one version of npm has been released since the last time the Node.js team has landed an npm upgrade PR, include separate links for each release. If there's a significant change, like a security fix or something addressing a significant regression, leave a 1-sentence summary highlighting that change. Also include

    ```markdown
    **r**: @jasnell
    ```

7. Submit the PR. The CI bots for node will notify #libuv that the new PR has been submitted, so there's no need to notify anyone on the team that it's been created.

### for io.js

Before starting, make sure that you're working from a clone of Node.js where:

* a remote named `upstream` points at `https://github.com/nodejs/node.git`
* a remote named `npm` points at `git@github.com:npm/io.js.git`

Then:

1. From the npm repo, `git checkout <tag>` the tag for whichever release is `latest` (_not_ `next`).
2. Run `make release`.
3. Where `x.y.z` is the version to which npm is being upgraded, run:

   ```sh
   cd /path/to/io.js
   git checkout master && git fetch --all && git merge --ff-only upstream/master
   git checkout -b npm-x.y.z
   rm -rf deps/npm
   cd deps
   tar xfz /path/to/npm/release/npm-x.y.z.tgz
   cd ..
   git add -A deps/npm && git commit -m "deps: upgrade to npm x.y.z"
   git cherry-pick 742b68d # apply @cjihrig's patch combining the changes to to get node-gyp working with io.js
   git cherry-pick 3bda6cb # apply @piscisaureus patch combining changes enabling delay-load hook by default
   git cherry-pick e52f963 # apply @rvagg's patch that checks for runtime compatibility for node-gyp
   git cherry-pick 902c9ca # apply @rvagg's patch to make node-gyp aware of nightly, next-nightly, and rc
   git cherry-pick 9f727f5 # apply @rvagg's patch to improve RC build detection
   git fetch --all && git rebase --whitespace=fix upstream/master
   git push npm npm-x.y.z
   ```

4. Run `./configure && make test-npm` and ensure that all of npm's tests continue to pass with the new version of npm.
5. Go to [the npm fork of io.js](https://github.com/npm/io.js) and create a pull request, ensuring that the base of the PR is node/master.
6. In the body of the PR, link to the release notes for that version. Also include

    ```markdown
    **r**: @Fishrock123
    **r**: @chrisdickinson
    ```

to call in reviewers from the io.js side. Then, after @iojs/collaborators have had a chance to review the PR, ping @othiym23 (if he's not running the release) and have him merge the signed-off on PR.

## Prereleases

To allow for community testing (and to minimize the number of *oh oops guess we screwed that up gotta do another official release real quick* moments), a delay has been introduced between publishing a build of npm and labeling it the `latest` released version of npm.

* When critical issues are found in the `next` or `vX.Y-next` releases, a new patch release will be published and tagged with `next` / `vX.Y-next`, to be promoted to `latest` and / or `vX.Y-latest` on the next Thursday.
* For now, we're optimizing for release consistency – every release happens on the same day of the week. If it turns out that testers aren't getting an adequate opportunity to vet new releases, we may switch to requiring each prerelease to have been published for a set interval before being promoted to an official release.
* In the event that there are absolutely no changes on a release series branch for a given week, there will be no prerelease cut for that week. If this happens for a few weeks in a row, we should probably have a talk about what's happening on the project.

## Stable and development branches

From time to time, it may make sense to maintain a stable branch while working on the next (major) version of npm. The `latest` and `next` release tags will always go on this stable branch.

* [@othiym23](https://github.com/othiym23) would prefer it if changes intended for the stable branch be landed on the development (master) branch first, and then cherry-picked onto the stable branch.
* [@isaacs](https://github.com/isaacs) prefers to merge from the stable branch to the development branch, to preserve the provenance of patches (and to simplify bisecting the revision tree).
* In practice, the difference between the branches may make [@isaacs](https://github.com/isaacs)'s strategy impracticable, but it should be the strategy tried first, with [@othiym23](https://github.com/othiym23)'s the fallback in cases where the merge is just too gnarly.

Either way, one of the duties of the release manager is to ensure that the stable and development branches are kept in sync at release time.

## Release managers

The current release managers are Forrest L Norvell / [@othiym23](https://github.com/othiym23), Rebecca Turner / [@iarna](https://github.com/iarna), and Kat Marchán / [@zkat](https://github.com/zkat).