### code review hours

Patch review hours are between 1700Z - 2300Z (10:00 a.m. PDT - 4:00 p.m. PDT) on weekdays.

### the process

* Each code change must include a corresponding test unless that's just not feasible with the current npm bootstrapping architecture.
* Review the tests:
    * Do the tests make sense?
    * Does the reviewer understand why the tests are the way they are?
    * Do the tests actually test the feature or bug fix?
* `npm run test-all` must pass for:
    * Node.js 0.10
    * Node.js 0.12
    * io.js latest
    * (clean tests on Node.js 0.8 are nice, but not required, as Node.js 0.8 support is in its twilight phase)
* PRs should include the why of the change, as well as the how if it's complicated enough that reading the code is unlikely to be enlightening.
* Keep commits compact enough that they can still be meaningfully reviewed – wait to squash until merging.
* PRs that wait for more than two weeks for tests and required changes will be closed; open a new PR when you're ready for us to look at it again.
* Changes should pass the [`standard`](http://npm.im/standard) style checker, which will become a must once the whole npm code base has been converted to `standard` style.

### stuff to look for

You know, beyond the process stuff.

* Tests for error conditions.
* Explicit errors for bad user input.
* Changes are relevant to purpose of the PR.
* All asserts have labels.
