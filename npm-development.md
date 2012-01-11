This page describes how to set up your environment for npm development.

Here's a way of getting started.

    git clone git://github.com/isaacs/npm.git
    cd npm
    make link

The `npm` command will now point to your checked out working copy.

If this does not work for you, try this:
```sh
git clone git://github.com/isaacs/npm.git
cd npm
make uninstall # or sudo make uninstall
make install # or sudo make install
npm link # or sudo npm link
```
/via [dscape][1]
[1]: https://twitter.com/#!/dscape/status/155026526470021120
