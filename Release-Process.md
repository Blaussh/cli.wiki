If you've never done a release you may want to start by looking at [Release Setup](https://github.com/npm/npm/wiki/Release-Setup).

The CLI supports two release series:
  * [`npm@3` (`master`)](https://github.com/npm/npm): The latest stable release.
  * [`npm@2` (`2.x`)](https://github.com/npm/npm/tree/2.x): npm's current long-term support (LTS) release, supported for the benefit of the [Node.js LTS working group](https://github.com/nodejs/LTS/).

## Monday: Planning the release

The CLI team meets every Monday at 15:00:00 GMT-0800 / PST (GMT-0700 when US Daylight Saving Time is in effect). The meeting is a Google Hangout attended by the CLI team and other interested stakeholders from npm, Inc., and is open to other interested parties. Please let [forrest@npmjs.com](mailto:forrest@npmjs.com) know if you're interested in joining before 12:00:00 US/Pacific.

This meeting's purpose is to determine what to include in that week's release, and typically has an agenda like the following:

1. How many of the CLI team's [in-progress pull requests](https://github.com/npm/npm/pulls) will be ready to ship this week?
2. Are there too many GitHub issues or pull requests assigned to team members?
  * [Forrest Norvell](https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+assignee%3Aothiym23)
  * [Kat Marchán](https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+assignee%3Azkat)
  * [Rebecca Turner](https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+assignee%3Aiarna)
3. On alternating weeks:
  * Review available dependency upgrades (`npm outdated -l` against each supported release series (currently `master` and `2.x`)).
  * Review [outstanding community pull requests](https://github.com/npm/npm/pulls) against `npm/npm`.
4. Review [outstanding pull requests against npm dependencies managed by the CLI team](https://github.com/npm/npm/wiki/npm-maintained-dependencies).
5. Does the team need to release a new `npm@2` (LTS) this week?
6. What's going into this week's release?
7. What does the team want to land in next week's release?
8. Is there anything marketable in upcoming releases?

## Tuesday: Preparing the release

Create a `release-x.y.z` branch on which to land all changes before finally releasing it to the respective target branch, so you can rebase / rewrite the branch's commits freely. Be aware that rebasing after you've started work on the release notes will mean you'll have to fix up _and check_ all the commitishes that are on the rebased branch.

npm releases alternate between upgrading npm's bundled dependencies and landing pull requests. The following steps depend on whether it's a PR or a dependency week:

If it's a PR week:

* Review the [open pull requests](https://github.com/npm/npm/pulls) on npm. Those pull requests have their own [review process](https://github.com/npm/npm/wiki/code-review-process). Our goal is to not let any PRs go for more than a week or two without some kind of feedback on next steps. If some are ready, see the [merging guidelines](https://github.com/npm/npm/wiki/merging-guidelines) on how we approach that.

If it's a dependencies week:

* Review the [open pull requests](https://github.com/npm/npm/wiki/npm-maintained-dependencies) on the packages that feed into npm, and merge any that are ready to go.
* Look for outdated dependencies with `npm outdated`. Each module updated should be done as a single commit with a commit subject of `package@version`. For modules we control, the body should have the PR(s) that went into this version as `PR-URL: https://github.com/npm/REPO/pull/<prnum>`.

## Wednesday: Closing the release

By Wednesday, at the end of the CLI team's work day, all of the team members have landed the work they intend to ship in that week's release on the release branch. Ideally, everything will have been reviewed by that point, so that on Thursday all that's left to do is the mechanical process of cutting the release. Sometimes things slip a little, but it's a bad idea to still be working on PRs on Thursday, so try to avoid it.

All PRs intended for inclusion in a release should be put into the #npm channel on npm's Slack, along with the developer's judgment on whether this PR is intended for master, LTS, or both.

## Thursday: Cutting the release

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

## upstreaming the releases to Node

_FRIDAY_

Before starting, make sure that you're working from a clone of Node.js where:

* a remote named `upstream` points at `https://github.com/nodejs/node.git`
* a remote named `npm` points at `git@github.com:npm/node.git`

Then:

1. From the npm repo, `git checkout <tag>` the tag for whichever release is `latest` (_not_ `next`).
2. Run `make release`.
3. Where `x.y.z` is the version to which npm is being upgraded, and `<branch>` is either `master` (for `3.x`) or `4.x` (for `2.x` LTS releases) run:

   ```sh
   cd /path/to/node
   git checkout <branch> && git fetch --all && git merge --ff-only upstream/<branch>
   git checkout -b npm-x.y.z
   rm -rf deps/npm
   cd deps
   tar xfz /path/to/npm/release/npm-x.y.z.tgz
   cd ..
   git add -A deps/npm && git commit -m "deps: upgrade npm ('in LTS' if 2.x) to x.y.z"
   mv .gitignore gitignore
   git status # make sure nothing from npm shows up
   mv gitignore .gitignore
   git fetch --all && git rebase --whitespace=fix upstream/<branch>
   git push npm npm-x.y.z
   ```

4. Run `./configure && make test-npm` and ensure that all of npm's tests continue to pass with the new version of npm.
5. Go to [the npm fork of node](https://github.com/npm/node) and create a pull request, ensuring that the base of the PR is node/master.
6. In the body of the PR, link to the release notes for that version. Also include

    ```markdown
    **r**: @Fishrock123
    **r**: @chrisdickinson
    ```

to call in reviewers from the Node side.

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

This process was originally requested in [#5852](https://github.com/npm/npm/issues/5852), which has a discussion that will be interesting to anybody reading this page.
