### A question

How can the npm CLI core team grant collaborators significantly increased latitude in merging patches and developing features without the core team having to sign off on everything directly?

### The problem

Lack of faith in the coverage provided by npm's tests, as well as inadequate QA automation / CI coverage for npm's supported platforms.

### Some context

I'm basically acting like a human band-aid over npm's technical debt. It's super not-sustainable, which is part of the reason for this plan. I would *love* to have the time to be working on this problem full-time, but I just do not, and probably won't until we get `npm@3` and the new registry out the door. There is a lot of work to be done here, but most of it is also super thingy and boring unless you're being goaded into doing it by a firehose of incoming issues (like, say, me).

### A solution

Get visibility into npm's test code coverage, increase test coverage to where both the core team and collaborators have more confidence in the tests and the CI, and get Windows CI running.

In the shortish term we want to get to a place where we *can* measure npm's coverage, and then fill in that coverage so that we can start reducing the incidence of new changes introducing regressions.

## The Plan

0. [ ] All the tests need to pass on Travis for all four supported Node and io.js versions (0.8, 0.10, 0.12, and latest iojs).
1. [ ] Get rid of the legacy tests by ensuring that all the cases covered by those tests are handled in `test/tap`.
2. [ ] Rewrite the test suite so we can meaningfully measure test coverage.
3. [ ] Write example unit, functional, and integration tests.
4. [x] Make it so that all the subdirectories under `test/tap` go away and all the related test cases generate their own fixtures at runtime.
5. [ ] Classify tests into tests that do and don't require a network connection to work (for Node and io.js CI).
6. [ ] Get tests passing on Windows.
7. [ ] Get Windows CI up and running.