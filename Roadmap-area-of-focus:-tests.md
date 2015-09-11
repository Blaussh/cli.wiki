### Revamped test suite
The team and project collaborators need to feel more confident in npm's quality when developing and releasing new versions of npm. Downstream packagers of npm need a test suite that is better suited to the needs of large-scale continuous integration and testing on Windows.
- remaining legacy tests converted into tap tests
- `test/disabled` converted into tap tests
- coverage / coveralls reporting
- test suite passing consistently in continuous integration on Linux (Travis)
- test suite passing (and as complete as possible) on Windows
- test suite passing consistently in continuous integration on Windows (Appveyor)
- tests separated into unit, functional (network-free), function (networked), and integration categories
- improved integration with Node.js / io.js `test-ci` tasks
