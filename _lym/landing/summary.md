# Add an IsBlank helper to services/api

`services/api/greeting.go` gains `IsBlank(name string) bool`, which returns true when `name` is empty or holds only whitespace.
`defaultName` now calls it instead of repeating the `strings.TrimSpace(name) == ""` check, so the blank rule lives in one place.
Behavior of `defaultName` is unchanged.

`TestIsBlank` in `greeting_test.go` is one table-driven test covering empty, spaces-only, mixed-whitespace-only, named, and named-with-surrounding-spaces inputs.

## Design decisions

- `IsBlank` uses `strings.TrimSpace`, so tabs and newlines count as blank along with spaces.
  This matches what `defaultName` already did.

## Merge danger

**Door:** two-way

**Blast radius:** small
