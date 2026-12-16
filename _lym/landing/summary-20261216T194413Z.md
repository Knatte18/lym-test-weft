# Add an IsEmptyName helper to services/api

`services/api/greeting.go` gains `IsEmptyName(name string) bool`, which returns true when `name` is empty or holds only spaces.
Nothing calls it yet, so the executable's output is unchanged.

`TestIsEmptyName` in `greeting_test.go` is one table-driven test covering empty, spaces-only, tab-and-newline and named inputs.

## Design decisions

- `IsEmptyName` trims the space character alone, because the requirement is "empty or only spaces".
  A name holding a tab or newline is therefore not empty, whereas `IsBlank` counts all whitespace as blank.
- `defaultName` keeps calling `IsBlank`, so a whitespace-only name still falls back to "world".

## Merge danger

**Door:** two-way
**Blast radius:** greeting
