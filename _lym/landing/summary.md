# Add ComposeFarewell beside ComposeGreeting in services/api

`services/api` gains `ComposeFarewell(name string) string`, which returns `Goodbye, <name>!`.
`main()` now prints the farewell after the greeting.

Both `ComposeGreeting` and `ComposeFarewell` take their default from a new unexported helper, `defaultName`, in `services/api/greeting.go`.
The helper returns `world` when `name` is empty or only whitespace, and `name` otherwise.
This keeps the existing `strings.TrimSpace` rule of `ComposeGreeting`, so greeting behaviour is unchanged.

`TestComposeFarewell` in `services/api/greeting_test.go` is table-driven and covers the same named, empty and whitespace-only cases as `TestComposeGreeting`.

## Design decisions

- The farewell lives in `greeting.go` and `greeting_test.go` next to `ComposeGreeting`, not in `main.go`, because that is where the greeting code sits.
- `ShoutGreeting` is untouched; it upper-cases `ComposeGreeting`'s result, so it gets its default through `defaultName` too.
- No new package, file or `go.mod`.

## To check by hand

Nothing was run by hand.
Run `go test ./...` in `services/api` and confirm `main` prints `Hello, world!` then `Goodbye, world!`.

## Merge danger

**Door:** two-way

**Blast radius:** local
