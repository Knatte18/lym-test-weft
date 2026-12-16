# services/api: add ComposeWelcome and print it from main

Adds `ComposeWelcome(name string) string` to `services/api/greeting.go`.
It returns `Welcome, <name>!` and uses "world" for an empty or whitespace-only name,
through the same `defaultName` fallback that `ComposeGreeting` and `ComposeFarewell` use.

`main()` now also prints `ComposeWelcome("")`, so the executable's output gains the line `Welcome, world!`.

`TestComposeWelcome` in `greeting_test.go` covers a named, an empty and a whitespace-only name,
in the same table form as the tests beside it.

## Merge danger

**Door:** two-way
**Blast radius:** services/api
