# Add an IsEmptyName helper to services/api

Adds `IsEmptyName(name string) bool` to `services/api/greeting.go`, with a table test in `greeting_test.go`.
It returns true when `name` is empty or holds only spaces.

It is narrower than the existing `IsBlank`, which treats any whitespace as blank:
`IsEmptyName` trims only the space character, so a name containing a tab or newline is not empty.
`IsBlank` and `defaultName` are unchanged, and the diff adds no production caller of the new helper.

## Merge danger

**Door:** two-way
**Blast radius:** api
