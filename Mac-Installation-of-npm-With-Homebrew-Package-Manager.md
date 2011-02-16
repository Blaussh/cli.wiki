To install Node + npm on Mac when using the homebrew package manager for Node, you will need to run the following commands after installing both normally.
```bash
$ npm config set root "/usr/local/Cellar/node/0.4.0/lib/node"
$ npm config set binroot "/usr/local/Cellar/node/0.4.0/bin"
$ npm config set manroot "/usr/local/Cellar/node/0.4.0/share/man"
```

Just make sure to replace the 0.4.0 part with the version of node you have installed.
**Failure to run these commands or alternative solution will result in Node being unable to find the packages npm installs!**

The downside to this solution is that it will require you reinstall all packages (or copy them to new installation's folders) with each version change.