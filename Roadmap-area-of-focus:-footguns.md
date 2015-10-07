# Footguns
There's no reason for these issues to exist. Either they're glaring usability faults, or they're issues that are easy to trigger and hard to spot.
- [`#8784`](https://github.com/npm/npm/issues/8784): Space between `npm unpublish package @version` causes a very bad thing to happen.
- `npm rm -g npm` should probably require a `-f` to make it do it, since it's an obvious footgun, at lest, if the npm being run is the one being removed.
