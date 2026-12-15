# Stopped: the greeting-helper change in services/api is overtaken by main

No change lands.
The requested change is to add an exported greeting helper to `services/api/main.go`, call it from `main()`, and then rename it to a clearer name.
Since this branch forked from `861f0bf`, main has made most of that change in a different form:

- `47e693a` added `Greeting(name string) string` in `services/api/greeting.go`, with a table test, and `main()` now prints `Greeting("")`.
- `c0226c2` added `ShoutGreeting`, which builds on `Greeting`.

The two commits on this branch (`f235810`, `ed1263a`) add a second helper, `FormatGreeting`, to `main.go` and wire `main()` to it.
That duplicates `Greeting` and conflicts with main's `main.go`.
The rename step would also overlap a separate pending change that renames `FormatGreeting` to `ComposeGreeting`.

## Way forward

Record which reading of the request applies as an added decision, then resume the run.
The choices are:

- (a) drop the change, because main already provides the helper and its call from `main()`;
- (b) rebase on main and rename `Greeting` to a more descriptive name such as `ComposeGreeting`, updating `ShoutGreeting`, `main()` and the tests (recommended);
- (c) keep a separate new helper beside `Greeting`.

## Merge danger

**Door:** two-way
**Blast radius:** api
