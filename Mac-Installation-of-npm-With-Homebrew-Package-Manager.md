To install Node + npm on Mac when using the homebrew package manager to install Node, you will need to run the following commands in Terminal after installing both normally.
```bash
npm config set root "/usr/local/Cellar/node/0.4.0/lib/node"
npm config set binroot "/usr/local/Cellar/node/0.4.0/bin"
npm config set manroot "/usr/local/Cellar/node/0.4.0/share/man"
```
Just make sure to replace the 0.4.0 part with the version of node you have installed.

Next you'll need to add the binroot to your $PATH. The best way to do this is to add a file to /etc/paths.d/ by running the following commands
```bash
sudo touch /etc/paths.d/node
sudo nano /etc/paths.d/node
```

This will bring up the file in the text editor nano where you'll be able to add the following line (paste on a new line if the file already has text in it)
```bash
/usr/local/Cellar/node/0.4.0/bin
```
Remember to replace the 0.4.0 with the version number of Node you are using. 

To exit the nano editor while saving your changes hit Control + X, then hit Y when it asks you if you want to save, then finally hit enter when it asks you what you want to save the file as.

Close your current Terminal window and start a new one to update the $PATH. Have fun using Node on Mac!


**Failure to run these commands or alternative solution will result in Node being unable to find packages that npm installs!**

The downside to this solution is that it will require you reinstall all packages (or copy them to new installation's folders) with each version change.