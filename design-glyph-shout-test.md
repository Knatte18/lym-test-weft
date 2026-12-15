# Cover ShoutGreeting with a table-driven test in services/api

`glyph-shout-test` · Task · enhancement · running · Code-Burler-Review

In services/api, ShoutGreeting has no test of its own. Add a table-driven test TestShoutGreeting beside the existing greeting tests, covering a normal name, an empty name and a whitespace-only name, with the expected strings taken from the helper's documented behaviour. Change no production code and add no new files unless the existing test file does not fit. Run the package tests with the hub's gate before finishing.