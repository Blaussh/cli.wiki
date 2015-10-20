The goal of this project will be to go over the UX of the cli.

### cli input

At least for documentation purposes, distinguish between "options to a command" and "configuration of npm" (eg stuff for the cache mostly). Comprehensively document all of the options that actually impact each command.

Rebecca is pretty opinionated about what constitutes options, eg `--production` is an option and should be documented on every command it effects. Duplicate documentation is a cost of the complexity– DRY _doesn't_ apply to documentation.

Review all of our documentation– distinguish tutorial from reference, etc. Cross-link all the time. Config should usually be cross-linked.

Ensure typo/abbreviation aliases don't show up in help/tab completion/etc, as they just muddy the waters, should be accepted but otherwise invisible. In contrast, ensure aliases with other names show up everywhere.

### cli output

Look at what we're outputting and make this more consistent. Document a standard that command output should follow, whatever that may be. What to do when STDOUT is a terminal, when it's not, etc.
`--json` should always get you machine readable output, along the lines of: 

```
{
  "status": "ok",
  "code": 0,
  "result": { … }
}
```

**There should be some form of machine readable progress indicator output.**

**Standardize how we report warnings.**

### errors:

Break out errors into categories as discussed in https://gist.github.com/chrisdickinson/a22d1f7c9876b24ce9a6
Find a way of doing more concise error output. This definitely includes the whole thing of moving the npm-debug.log around.

With `--json` errors should should follow the normal output style:
```
{
  "status": "error",
  "code": 17,
  "result": { … }
}
```

### misc:

* **npmo needs better UX for setting up npm cli particularly, an installer for npm and its config for windows**

* **consider rethinking the `latest` tag and what this means across npm install / npm outdated / npm update**
