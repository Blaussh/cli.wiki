Also carrying on from: https://github.com/npm/npm/wiki/npm%E2%87%94Angular-brainstorming-session

**The top level concerns for Polymer use of npm are:**

* **Need for a flat directory structure.** HTML Imports are not package aware. Each package requires a convention to go get the correct path. 
  * Rob's last conversation with Laurie suggested preference from npm was that we solve this with a post-install step. Current thinking?
  * Related: Angular were proposing a new directory called `browser_modules` is created as sibling of the node_modules directory and the flat dependency tree is serialized there. In order for client-side build tools to be able to process packages fetched via npm, we need the flattened dependency tree to be serialized onto the file system. Since the current node_modules directory contains serialized representation of the node.js dependency tree which is not flat, it is not suitable for storage of the browser dependencies.
  * Why not scopes? Whether a dependency is used in the browser context or server context is a property of the package it is used in, not of the package that is being depended on. Take lodash for example. We don't want to have a browser version of lodash and server version of lodash, we just want to specify if lodash is to be used in server or browser context (or both). We also need different dependency resolution algorithm for browser dependencies and scopes don't address this at all.
* **A resolver that is package aware and works with our ideal setup for Polymer elements**
* **Namespace pollution concerns** - how much do scoped packages help with this?

## 2. `browserDependency` denotation in package.json

Ideal scenario is a dependency graph that is disconnected from the other dependency graph in the project. 

Polymer elements and Web Component packages tend to ship code that is only going to be used in the browser. This is similar to the use-case presented by Angular where they delineate two classes of code - one for the server-side and another for the client. We share the desire for `browserDependencies - a field of deps that could be installed flat with some level of user-facing warnings that avoid the resolution challenges developers face today.

```js
{
  "name": "my-polymer-app",
  "version": "1.0.0",
  "devDependencies": {
    "vulcanize": "^0.20.1"
  },
  "browserDependencies": {
    "paper-elements": "^0.5.0",
    "core-elements": ^0.5.0" 
  }
  ...
}
```

### Other notes

What is the error condition story in npm@3? Error by default on incompatible packages?

Even with full deduping in npm@3, peer dependencies could be used for dependencies like build and workflow tooling. Some machinery for ensuring browserDependencies and normal dependencies are in sync could cover use-cases like Template engines, where you have runtime and compiler dependency frustrations.

## 3. separate install flow for client side

In Polymer land, we're being conservative with our approach to ES6 (for now) to avoid introducing additional tooling overhead to our userbase. That said, we are generally interested in support for client-side modules having a separate workflow with its own semantics. We're interested in transpilation steps having first-class support in packages, but mandating browser modules be written in ES6 might make things tricky. Addy shares concern that Forrest had about freezing out legacy module users in the short-term.

## 4. separate browser-development lifecycle

> Allow packages for frameworks like Angular or Ember to specify a transpilation, minification, or bundling steps (for example -- work would be necessary to figure out the correct set of hook points). Keep those points undefined and undocumented for a while so we have freedom to decide on which approach works the best in practice.

Interested in current thinking here as notes weren't detailed.
