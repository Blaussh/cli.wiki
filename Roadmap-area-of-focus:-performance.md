# Improve npm performance
Good performance is a feature. Bad performance is a bug. The new installer in `npm@3` is doing more, and so it's even more important to ensure that npm isn't doing unnecessary work, and is doing necessary work as efficiently as possible.
- [`#8826`](https://github.com/npm/npm/issues/8826): `npm@3` wants to be faster
- create a benchmark suite
- profile benchmark suite and use that to populate the rest of this section ([quick and dirty analysis](https://github.com/npm/npm/issues/8826#issuecomment-138737533))
