This process was originally requested in [#5852](https://github.com/npm/npm/issues/5852), which has a discussion that will be interesting to anybody reading this page.

## Basic release process

npm has a weekly release schedule. The release managers publish new releases every Thursday, and follow this procedure for each active branch of npm:

1. The release manager ensures that all tests are passing for the branch. *(TBD: CI should take care of this for us.)*
2. The release manager updates the [changelog](https://github.com/npm/npm/blob/master/CHANGELOG.md) with salient changes for that release, calling out any breaking changes.
3. The release manager runs [`npm version minor` or `npm version patch`](https://www.npmjs.org/doc/cli/npm-version.html) on the branch. The git release tags are **[always signed](http://git-scm.com/book/en/v1/Git-Basics-Tagging#Signed-Tags) with GnuPG** by a npm core team member.
4. The release manager runs [`make publish`](https://github.com/npm/npm/blob/b6bb7461824d4dc1c0936f46bd7929b5cd597986/Makefile#L178-L183) on the branch. This:
    1. Ensures that the docs have been built correctly.
    2. Ensures that all changes and tags have been pushed to the appropriate branch on GitHub.
    3. Publishes `npm` to the registry, setting the [release tag](https://www.npmjs.org/doc/cli/npm-tag.html) to `vX.Y-next` (**not** `latest`, for reasons described below).
5. *If the current branch is the stable branch for npm development,* the release manager runs [`make tag`](https://github.com/npm/npm/blob/b6bb7461824d4dc1c0936f46bd7929b5cd597986/Makefile#L175-L176), which promotes `vX.Y-next` to `latest`. Otherwise, the release manager will set the release tag for that branch appropriately.
6. If necessary, the release manager will set any other tags on the release (e.g. `v3.0-next`, `next`). *(The current release tags for npm can be found by running `npm dist-tags ls npm`.)*
7. Update the documentation from the [docs repo](https://github.com/npm/docs):

    ```sh
    git push origin +master:deploy-staging
    git push origin +master:deploy-production
    ```

    If you get dissed with an "Everything up-to-date" message, make an empty commit and push again:

    ```sh
    git commit -avm "emptiness" --allow-empty
    ```

8. The release manager will tweet about the new release!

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

Because [@othiym23](https://github.com/othiym23) volunteered to manage the changelog, he is the primary release manager for npm. npm is [@isaacs](https://github.com/isaacs)'s baby, and he still is very involved with the release process. [@domenic](https://github.com/domenic) and [@timoxley](https://github.com/timoxley) are also members of the npm core team, and may end up wearing the release manager hat from time to time. The [GitHub release list](https://github.com/npm/npm/releases) clearly indicates who was responsible for each release / who you should yell at if a really bad release still makes it to `latest` somehow.