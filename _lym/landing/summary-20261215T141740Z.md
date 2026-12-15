# services/api: add ComposeFarewell beside ComposeGreeting

Adds a farewell path to the `services/api` executable, parallel to the greeting.

- `defaultName` in `greeting.go` returns `world` for an empty or whitespace-only name and the name otherwise.
  `ComposeGreeting` now calls it instead of inlining the check.
- `ComposeFarewell(name)` returns `Goodbye, <name>!` through the same helper, so greeting and farewell share one default-name rule.
- `TestComposeFarewell` in `greeting_test.go` covers the named, empty and whitespace-only cases `TestComposeGreeting` covers.
- `main()` prints the farewell after the greeting.

## Design decisions

- The farewell lives in `greeting.go` beside `ComposeGreeting`, not in `main.go`, because `main` moved the greeting helpers there.
- `defaultName` keeps the whitespace-only rule `ComposeGreeting` already had, so the greeting's behaviour is unchanged.
- The branch's earlier copy of `ComposeGreeting` in `main.go` and its `main_test.go` are dropped in the merge of `main`, which already holds both under `greeting.go` and `greeting_test.go`.
- No `go.mod` is added: `services/api/go.mod` from `main` declares the module.

## Merge danger

**Door:** two-way
**Blast radius:** services/api
