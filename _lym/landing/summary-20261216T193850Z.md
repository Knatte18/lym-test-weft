# services/api: add an IsBlank helper

Adds `IsBlank(name string) bool` to `services/api/greeting.go`.
It returns true when `name` is empty or holds only whitespace, and false otherwise.

`defaultName` now calls `IsBlank` instead of repeating the `strings.TrimSpace(name) == ""` check,
so the greeting helpers and `IsBlank` share one definition of a blank name.

`TestIsBlank` in `greeting_test.go` is one table-driven test covering the empty string, spaces only, mixed whitespace, a plain name and a name with surrounding spaces.

## Design decisions

- Blank means whitespace, not only the space character:
  it matches the existing `defaultName` rule, which the greeting tests already pin with a `" \t\n"` row.
- The test suite is not run as part of writing this change;
  the package's tests run in the verification that follows on the committed tree.

## Merge danger

**Door:** two-way
**Blast radius:** services/api
