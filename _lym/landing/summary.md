# services/api: rename Greeting to ComposeGreeting

Renames the exported helper `Greeting` in `services/api/greeting.go` to `ComposeGreeting`.
It builds the whole greeting sentence, and the new name says so.
The rename is surgical: the declaration and its doc comment, the call inside `ShoutGreeting`, the call in `main()`, and the table-driven test `TestGreeting`, now `TestComposeGreeting`, with its call and failure message.
No signature or behaviour changes: a name that is empty or only whitespace still falls back to "world".
`ShoutGreeting` keeps its name.

## Design decisions

- The rename was first asked for on a helper named `FormatGreeting`, which `main` replaced with `Greeting` and `ShoutGreeting` before this landed.
  The branch merges `main` and renames `Greeting` instead.
  The merge drops the branch's own `FormatGreeting` helper and its `main_test.go`, which duplicated `Greeting` and its test,
  so the net diff against `main` is the rename alone.

## Merge danger

**Door:** two-way
**Blast radius:** services/api
