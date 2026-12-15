# Cover greeting name edge cases in services/api on the farm gate

`glyph-farm-gate` · Task · enhancement · starting · Worktree-Create

In services/api, add one table-driven test TestComposeGreetingNames beside the existing greeting tests, covering a name with surrounding spaces, a name with a non-ASCII letter and a very long name, with expected strings taken from the helper's documented behaviour. Change no production code. Run the package tests with the hub's gate before finishing.