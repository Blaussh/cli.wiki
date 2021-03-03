All tests are written using [tap](http://www.node-tap.org/api/) as our test framework.

Before running any tests make sure you install the cli dev dependencies using the cloned repo itself:

```sh
$ cd /path/to/cloned/npm/cli
$ node . install
```

You may then run all tests:

```sh
$ node . test
```

In order to run a single test, just execute the test file directly:

```sh
$ node test/lib/ls.js
# runs `npm ls` tests
```

If you need files on disk as part of your test, we use
[tap fixtures](https://node-tap.org/docs/api/fixtures/) to handle that:

```js
var path = require('path')
var t = require('tap')

t.test('test something', t => {
  const path = t.testdir({
    'package.json': JSON.stringify({
      name: 'my-example-package',
      version: '1.0.0'
    })
  })
  t.ok(path, 'should return file path to a folder containing the created fixtures')
})
```

If you need to mock modules (by modules I mean anything you `require`), you can use
[require-inject](https://npmjs.com/package/require-inject). 

Using it looks like:
```js
test('name-of-group-of-tests', function (t) {
  var gentlyRm = requireInject('../../path/to/module/being/tested.js', {
    'mocked-module': {…mocked version…}
    '../../path/to/mocked/module.js': {…mocked version…}
  })
})
```