= Mocking npm.commmands =

You cannot trivially add a mock command to `npm.commands`.  `npm.commands` does not actually contain functions; it contains properties which will load the needed modules when accessed, and cache them.

This is not evident when you try to write to a property, because npm does not run in `strict` mode.  (In strict mode it would throw).

To mock an element of `npm.commands`, you must add `configurable: true` on this line: https://github.com/npm/npm/blob/master/lib/npm.js#L227

Then you must delete the existing property; then you can set it:

```
delete npm.commands.outdated
npm.commands.outdated = mockOutdated
```