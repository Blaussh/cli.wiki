# Troubleshooting Common Problems

### EPERM, EACCES

* Try again with `sudo`. e.g. `sudo npm install express -g`. or
* [Reinstall node so it doesn't require sudo](https://gist.github.com/isaacs/579814).

### ENOSPC

You are trying to install on a drive that either has no space, or has no permission to write.

* Free some disk space or
* Set the tmp folder somewhere with more space: `npm config set tmp /path/to/big/drive/tmp` or
* [Reinstall node](https://gist.github.com/isaacs/579814) somewhere writable with lots of space.

### 404/503

* It's most likely a temporary npm server glitch. Check [npm server status](https://twitter.com/npmjs) and try again later.
* If the error persists, perhaps the published package is corrupt. Contact the package owner and have them republish the package at the version that's having problems.

### SyntaxError: Unexpected token X at Object.parse

* Possible temporary npm server glitch, or corrupted local server cache. Run `npm cache clear` and/or try again later. 
* Check that it's not a problem with a package you're trying to install (e.g. invalid `package.json`).

### Other

* Some strange issues can be resolved by simply running `npm cache clear` and trying again.