Setting up to do releases
-------------------------

I use a separate clone from my usual working copy for the purposes of releases:

    git clone git@github.com:npm/npm.git npm-release

Only allow fast forward on pull– this stops pull's default to merging when
it can't do this.  We never want merges and if your `master` branch is out
of sync with `origin/master` then you can fix that with
`git fetch origin ; git reset --hard origin/master`

    git config pull.ff only

Similarly, we only merge branches that have been rebased on to master. This means
they MUST be able to fast forward on to master. While merging would fast forward
by default, this stops accidental merge commits from happening.

    git config merge.ff only

And finally, this gets us refs for pull requests which makes them a lot easier to deal with:

    git config --add remote.origin.fetch "+refs/pull/*/head:refs/remotes/origin/pr/*"

You'll also need a copy of the docs repo:

    git clone git@github.com:npm/docs.git

Signing Key
-----------

You're also going to need a gpg key to sign releases with. We've been using https://keybase.io/ to store/verify our public keys.

Setuping up for Node/io.js
--------------------------

To send pull requests with the new npm you'll need clones of the legacy Node.js:

    git clone git@github.com:npm/node.git -o npm release-node-legacy

And in `release-node-legacy`:

    git remote add upstream git@github.com:nodejs/node-v0.x-archive.git

Similarly, for converged Node / io.js:

    git clone git@github.com:npm/io.js.git -o npm release-node

And in release-iojs:

    git remote add upstream https://github.com/nodejs/node.git
