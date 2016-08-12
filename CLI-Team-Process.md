Like all of the npm CLI team's process, this page documents what we've put together to help us reach our own goals of consistently releasing high-quality software without giving up on the goal of maintaining a healthy work / life balance. Because the team serves the needs of the npm OSS community, our hope is that having this publicly documented will make it easier for you to contribute to the project in a way that suits you. This is a snapshot of process in progress, and we welcome your feedback and suggestions – in fact, this process would not exist had it not been requested by [@timoxley](https://github.com/timoxley) in [#5852](https://github.com/npm/npm/issues/5852).

#### NEW RELEASE CADENCE

Releasing npm has been, for the most part, a very prominent part of our weekly process process. As part of our efforts to find the most effective ways to allocate our team's resources, we decided last month that we would try and slow our releases down to a monthly cadence, and see if we found ourselves with as much extra time and attention as we expected to have. Process experiments are useful for finding more effective ways to do our work, and we're at least going to keep doing this for a whole quarter, and then measure how well it worked out. It's entirely likely that we'll switch back to a more frequent cadence, specially if we find that the value that weekly cadence was providing the community is not worth sacrificing for a bit of extra time. Does this affect you significantly? Let us know!

## The npm release train

To allow for community testing (and to minimize the number of _oh oops guess we screwed that up gotta do another official release real quick_ moments), there is a 4-week delay between publishing a new version of npm and labeling it the `latest` (stable) version of npm and [submitting it as a dependency upgrade](https://github.com/nodejs/node/pulls?utf8=%E2%9C%93&q=is%3Apr+label%3Anpm+) to the Node.js project. The newly-published testing release is given a [`dist-tag`](https://docs.npmjs.com/cli/dist-tag) of `next-x`, where `x` is the semver-major component of that release's version.

* When critical issues are found in the `next-x` releases, a new patch release will be published and retagged as `next-x`, to be promoted to `latest-x` on the following Thursday.
* This release cadence is optimized for _consistency_ – new releases happen every four weeks, on the same day of the week. If it turns out that testers aren't getting an adequate opportunity to vet new releases, we may switch to requiring each testing release to have been published for a set interval before being promoted to an official release.
* In the event that there are absolutely no changes on a semver-major branch for a given release day, there will be no release for that branch. If this happens for a few releases in a row, we should probably have a talk about what's happening on the project.

There are two supported release branches for npm:
  * [`npm@3` (`master`)](https://github.com/npm/npm): The latest stable release.
  * [`npm@2` (`lts`)](https://github.com/npm/npm/tree/lts): npm's current long-term support (LTS) release, supported for the benefit of the [Node.js LTS working group](https://github.com/nodejs/LTS/).

## Release roles

Each release has a _release manager_, who is responsible for landing that release's pull requests and dependency upgrades, ensuring that the tests pass for the release branch, writing the release notes, and running through the actual release process (see below). The current release managers are the npm CLI team:

* Forrest L Norvell / [@othiym23](https://github.com/othiym23)
* Kat Marchán / [@zkat](https://github.com/zkat)
* Rebecca Turner / [@iarna](https://github.com/iarna)

If you're a release manager, but haven't yet done a release, you may want to start by looking at the [release setup notes](https://github.com/npm/npm/wiki/Release-Setup).

Every week, the team will also choose a _release referee_, who is responsible for checking in with the release managers and ensuring that they're following their own process (which has proven to be tricky in the past, as the team sometimes wants to _ship a lot of stuff_ rather than _ship what's ready_, which subverts the entire purpose of having a weekly release cadence). The release referee can't also be a release manager in that same week, and also doesn't need to be a member of the release team. This has often been

* Laurie Voss / [@seldo](https://github.com/seldo)

when Forrest, Kat, or Rebecca haven't been available.

## npm's weekly cadence

### Monday: Planning the release

The CLI team meets every Monday at 13:30:00 GMT-0800 / PST (GMT-0700 when US Daylight Saving Time is in effect). The meetings are private, but can be joined by interested community members on a Google Hangout by request.

This meeting's purpose is to determine what to include in that week's release, and typically has an agenda like the following:

1. How many of the CLI team's [in-progress pull requests](https://github.com/npm/npm/pulls) will be ready to ship this week?
2. Are there too many GitHub issues or pull requests assigned to team members?
  * [Forrest Norvell](https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+assignee%3Aothiym23)
  * [Kat Marchán](https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+assignee%3Azkat)
  * [Rebecca Turner](https://github.com/issues?utf8=%E2%9C%93&q=is%3Aopen+assignee%3Aiarna)
3. On alternating weeks:
  * Review available dependency upgrades (`npm outdated -l` against each supported release series (currently `master` and `lts`)).
  * Review [outstanding community pull requests](https://github.com/npm/npm/pulls) against `npm/npm`.
4. Review [outstanding pull requests against npm dependencies managed by the CLI team](https://github.com/npm/npm/wiki/npm-maintained-dependencies).
5. Does the team need to release a new `npm@2` (LTS) this week?
6. What's going into this week's release?
7. What does the team want to land in next week's release?
8. Is there anything marketable in upcoming releases?
9. Who is this week's release referee?
10. Update release milestones & the road map weekly focus.

### Tuesday: preparing the release

Create a `release-x.y.z` branch on which to land all changes before finally releasing it to the respective target branch, so you can rebase / rewrite the branch's commits freely. Be aware that rebasing after you've started work on the release notes will mean you'll have to fix up _and check_ all the commitishes that are on the rebased branch.

npm releases alternate between upgrading npm's bundled dependencies and landing pull requests. The following steps depend on whether it's a PR or a dependency week:

All pull requests _must be reviewed_ by a member of the CLI team before being merged into the release branch. The [review process](https://github.com/npm/npm/wiki/code-review-process) is pretty flexible and straightforward, but it _must_ be followed, and if the team decides that a change isn't ready to ship, it'll be punted to the next release with little ceremony. A week isn't too much longer to wait (although in some rare cases, tricky patches have taken up to a few months to be included).

Once a pull request has been reviewed and :sheep:ed, there is a relatively unfussy [process for merging](https://github.com/npm/npm/wiki/merging-guidelines) the PR.

If it's a dependencies-upgrade week:

* Dependency upgrades should be landed as commits on the release branch `release-x.y.z`.
* Look for outdated dependencies with `npm outdated -l`.
* Each module updated should be done as a single commit with a commit subject of `package@version`.
* For modules we control, the body should have the PR(s) that went into this version as `PR-URL: https://github.com/npm/REPO/pull/<prnum>`.

### Wednesday: Closing the release

By Wednesday, at the end of the CLI team's work day, all of the team members have landed the work they intend to ship in that week's release on the release branch. Ideally, everything will have been reviewed by that point, so that on Thursday all that's left to do is the mechanical process of cutting the release. Sometimes things slip a little, but it's a bad idea to still be working on PRs on Thursday, so try to avoid it.

All PRs intended for inclusion in a release should be put into the #npm channel on npm's Slack, along with the developer's judgment on whether this PR is intended for master, LTS, or both.

When selecting PRs to merge, you should use the list appropriate to the release you are preparing:

* [latest](https://github.com/npm/npm/pulls?utf8=✓&q=is%3Apr+is%3Aopen+milestone%3Anext-next+label%3Amerge-to-latest)
* [lts](https://github.com/npm/npm/pulls?utf8=✓&q=is%3Apr+is%3Aopen+milestone%3Anext-next+label%3Amerge-to-lts)

### Thursday: Cutting the release

Thursday is release day, and each branch's release manager follows this procedure:

1. The release manager ensures that all tests are passing for the release branch.
1. The release manager updates the [changelog](https://github.com/npm/npm/blob/master/CHANGELOG.md) with salient changes for that release, calling out any breaking changes. You can get a head start on the changelog by running `scripts/gen-changelog`, which will do its machine best to generate a changelog for you and stick it at the top of `CHANGELOG.md`. It's not a very smart script though, so you'll still need to edit the result.
1. The release manager gets a CLI team member to review the release notes for content and style.
1. The release manager merges all the changes into the respective target branch, from the release branch.
1. The release manager runs [`npm version minor` or `npm version patch`](https://www.npmjs.org/doc/cli/npm-version.html) on the branch. The git release tags are **[always signed](http://git-scm.com/book/en/v1/Git-Basics-Tagging#Signed-Tags) with GnuPG** by a npm core team member.
1. The release manager runs [`make publish`](https://github.com/npm/npm/blob/b6bb7461824d4dc1c0936f46bd7929b5cd597986/Makefile#L178-L183) on the branch. This:
    1. Ensures that the docs have been built correctly.
    1. Ensures that all changes and tags have been pushed to the appropriate branch on GitHub.
    1. Publishes `npm` to the registry, setting the [release tag](https://www.npmjs.org/doc/cli/npm-tag.html) to `vX.Y-next` (**not** `latest`, for reasons described above).
1. The release manager cuts and pastes the release notes to the tag notes for the release at <https://github.com/npm/npm/releases>. The box that indicates this is a pre-release version should be _checked_.
1. The release manager edits the previous release(s) that were on testing, _unchecking_ the pre-release checkbox.
1. The release manager runs `npm dist-tag ls` to find out what the current version of `npm@next` is, and uses `npm dist-tag set` to set that version to be `latest`.
1. The release manager runs `npm dist-tag set npm@<version> next`, where `<version>` is the version that was just published.
1. The release manager cleans up the `vX.Y-next` that was generated as part of the publish process, using `npm dist-tag rm npm vX.Y-next`.
1. From the [docs repo](https://github.com/npm/docs), pull down any changes that have been made to content in the docs repo and then push to trigger an automatic update of the CLI documentation :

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

1. The release manager tweets about the new release!

### Friday: Cleanup, pushing to `nodejs/node`, and triage

#### Update the milestones

1. Rename the `next-x` milestone to the actual version number released.
2. Rename the `next-next-x` milestone to `next-x`.
3. Create a new `next-next-x` milestone with a due date two weeks out.
4. Go into this week's milestone and close all of the issues / PRs that landed this week, making sure to thank all of the contributors. Move any that didn't land into the `next-next-x` milestone.
5. Go to the [milestones](https://github.com/npm/npm/milestones) screen and close the now fully completed milestone for this week.

#### Submitting the new `latest-x` to Node.js

Before starting, make sure that you're working from a clone of Node.js where:

* a remote named `downstream` points at `https://github.com/nodejs/node.git`
* a remote named `npm` points at `git@github.com:npm/node.git`

Then:

1. From the npm repo, `git checkout <tag>` the tag for whichever release is `latest` (_not_ `next`).
2. Run `make release`.
3. Where `x.y.z` is the version to which npm is being upgraded, and `<branch>` is either `master` (for `3.x`) or `v4.x-staging` (for `2.x` LTS releases) run:

   ```sh
   cd /path/to/node
   git fetch --all && git checkout -b npm-x.y.z downstream/<branch>
   rm -rf deps/npm
   cd deps
   tar xfz /path/to/npm/release/npm-x.y.z.tgz
   cd ..
   git add -A deps/npm && git commit -m "deps: upgrade npm ('in LTS' if lts) to x.y.z"
   mv .gitignore gitignore
   git status # make sure nothing from npm shows up
   mv gitignore .gitignore
   # build a new copy of node, the `icu` bits are needed by the license builder
   # the path bits make sure you're using stock system components
   PATH=/sbin:/usr/sbin:/bin:/usr/bin ./configure --with-intl=small-icu --download=icu
   PATH=/sbin:/usr/sbin:/bin:/usr/bin make
   tools/license-builder.sh && git add LICENSE && git commit -m "doc: update npm LICENSE using license-builder.sh"
   git fetch --all && git rebase --whitespace=fix downstream/<branch>
   git push npm npm-x.y.z
   ```

4. Run the tests with this new version of node with:
   ```
   PATH=/sbin:/usr/sbin:/bin:/usr/bin make test-npm
   ```
   The path bit is _especially_ important here as it ensures that there's no
   way for you to accidentally use the wrong version of node or npm to test
   with.
5. Go to [the npm fork of node](https://github.com/npm/node) and create a pull request, ensuring that the base of the PR is node/master.
6. In the body of the PR, link to the release notes for that version. Also include

    ```markdown
    **r**: @Fishrock123
    **r**: @chrisdickinson
    ```

to call in reviewers from the Node side.

#### CLI triage

The CLI's triage meeting is on Friday at 11:00:00 GMT-0800 / PST (GMT-0700 when US Daylight Saving Time is in effect). The meeting is a Google Hangout attended by the CLI team, npm, Inc's support team, and other interested stakeholders, and is open to other interested parties. Please let [forrest@npmjs.com](mailto:forrest@npmjs.com) know if you're interested in joining before 12:00:00 US/Pacific.

The purpose of this meeting is to triage the [open issues](https://github.com/npm/npm/issues) on the npm issue tracker. It's intended to ensure that issues aren't left without feedback for too long, and also to train the support team to respond to issues more quickly and accurately. In the future, the support team will probably take over responsibility for labeling all incoming issues and handling the subset that are support requests.

The npm issue tracker is unusually active, and there are a relatively small number of people active on it. This means that the number of open issues and unhandled support requests can get quite large. However, the team is currently working on knocking down the backlog of issues, and hopes to be caught up sometime early in 2016. In general, this is the agenda of the triage meeting, from most to least important:

1. See if any issues have been filed on npm's internal issue tracker that are either highly urgent or have security implications.
2. Classify unlabeled issues as [`support`](https://github.com/npm/npm/issues?q=is%3Aopen+is%3Aissue+label%3Asupport) tickets, [`feature-request`](https://github.com/npm/npm/labels/feature-request)s, or [`bug`](https://github.com/npm/npm/labels/bug)s.
3. Assess the urgency and importance of open `bug`s.
4. Determine if feature requests fit into the CLI [road map](https://github.com/npm/npm/wiki/Roadmap), and if so, in which category.

To date, the team has never made it through all four of these steps in the hour allotted for the meeting.
