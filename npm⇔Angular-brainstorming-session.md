@isaacs @othiym23 @linclark from npm attending

## 1. `peerDependency` as warning rather than error?

Instead of blocking developers or making them feel like control over resolving version conflicts in front-end apps has been taken out of their hands, turn it into a "list of problems" (@isaacs's phrase) they can work through.

## 2. `browserDependency` stanza in package.json

Igor delineated a difference between "dependencies" and "tools", and showed that while both browser and server-side applications ship tools, there are two other classes of code: code that will only ever be run on the server, and code that will only ever be run in the browser. Adding `browserDependencies` would also introduce the possibility that all `browserDependencies` should be installed flat, with warnings or errors if this leads to dependency hell.

## 3. separate install flow for client side

Treat client-side modules as a separate layer, or a separate workflow, with its own semantics. Try to get everyone on the ES6 cowpath, perhaps blessing a specific transpilation step like `babel`, perhaps simply by mandating that browser modules be written in ES6 and making the actual transpilation strategy a hidden implementation detail. Forrest raised an objection that this would freeze out legacy AMD users, but we need to touch bases with developers and find out how real this concern is.

## 4. separate browser-development lifecycle

Allow packages for frameworks like Angular or Ember to specify a transpilation, minification, or bundling steps (for example -- work would be necessary to figure out the correct set of hook points). Keep those points undefined and undocumented for a while so we have freedom to decide on which approach works the best in practice.

Maybe this can be done outside npm?

## 5. support Angular 1 and Angular 2 side-by-side

We eventually decided that a workable solution to this is simply to package the Angular 1 and Angular 2 apps as separate packages, each with their own dependency graphs, but this is a scenario that Igor is interested in supporting.

## 6. allow packagers to hint at dependency module formats and necessary target formats

(e.g. ES6 modules depending on lodash or other CJS modules with their own CJS dependency graphs)

Usage scenario: I have a web app. There's a server like e.g. beefy for supporting development, and that server uses `lodash`, which comes from the registry in CJS format. I also am using Angular 42, which depends on that same version of `lodash` (say, `lodash@112`). Angular 42 is written as ES7 module literals, and needs to consume `lodash` as also a set of module literals. `lodash@112` has 41,284 CJS dependencies, which _also_ need to become ES7 module literals. Angular needs some way of telling npm that the `lodash` bundled with it needs to be translated, shimmed, or otherwise adapted to be in a format compatible with Angular.

## 7. Reach out to &yet, Bocoup, QuickLeft, and other large-scale JS development consultancies and find out what works best for them.

Are they dealing with AMD? Do they need to be able to migrate from Angular 1 to Angular 2 apps piecemeal? How do they feel about mandating ES6 modules for browser-side apps? What strategies do they want to use to get from here to our glorious ES6 module future?

@linclark, @isaacs, is there anything else I'm forgetting?