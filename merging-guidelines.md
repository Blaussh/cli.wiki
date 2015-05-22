Merging pull requests
---------------------

Checkout the pull request you want to merge:

    git checkout -b pr/##### upstream/pr/#####

Rebase it on to master. We do this interactively to let you visually ensure
that only the correct commits are included.  It also gives you an
opportunity to squash commits or reword commit messages.  The latter is
common to give more context to future code-archeologists.

    git rebase --interactive master

Make sure each commit has a PR-URL line in its commit body pointing to this PR:

    PR-URL: https://github.com/npm/REPO/pull/<prnum>

Further, if the commit is resolving an issue, make sure it has:

    Fixes: #<issuenum>

Once that looks good we rebase again to clean up any whitespace errors that got committed:

    git rebase --whitespace=fix master

Verify that tests pass with the change:

    npm run test-all

If they don't pass, either fix the problem or pass it back to the comitter.

If everything looks good:

    git checkout master
    git merge --ff-only pr/#####
    git push