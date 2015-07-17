Merging pull requests
---------------------

Pull requests may target multiple branches at a time. If you're merging to more than one at a time, please make a comment about that in the pull request's comments section, then follow these instructions for each of the branches you're targeting. Note that pull requests, for the most part, should be merged into *release* branches (meaning, `2.x-release` and `3.x-release` and such), not directly. This allows the release manager to do any required rewrites before the final tag, safely.

Checkout the pull request you want to merge:

    git checkout -b pr/##### upstream/pr/#####

Rebase it on to the target branch. We do this interactively to let you visually ensure
that only the correct commits are included.  It also gives you an
opportunity to squash commits or reword commit messages.  The latter is
common to give more context to future code-archeologists.

    git rebase --interactive <2.x-release|3.x-release|etc>

Make sure each commit has a PR-URL line in its commit body pointing to this PR:

    PR-URL: https://github.com/npm/REPO/pull/<prnum>

Further, if the commit is resolving an issue, make sure it has:

    Fixes: #<issuenum>

Once that looks good we rebase again to clean up any whitespace errors that got committed:

    git rebase --whitespace=fix <2.x-release|3.x-release|etc>

Verify that tests pass with the change:

    npm run test-all

If they don't pass, either fix the problem or pass it back to the committer.

If everything looks good:

    git checkout <2.x-release|3.x-release|etc>
    git merge --ff-only pr/#####
    git push

Once you're done, comment on the pull request if it wasn't automatically closed with the SHA1 of the pushed commit, and if all target branches have been merged to, close it.