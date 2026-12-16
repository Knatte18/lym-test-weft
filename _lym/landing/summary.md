# services/api: add a Farewell helper

Adds `Farewell(name string) string` to `services/api/greeting.go`.
It returns a farewell for `name`, such as `Goodbye, Ada!`, and uses `world` when the name is empty or whitespace.

## Design decisions

- `Farewell` returns `ComposeFarewell(name)` and holds no logic of its own.
  `ComposeFarewell` already builds the same farewell, so a second copy of that logic would let the two drift apart.
- `ComposeFarewell`, its test and `main` stay unchanged.

## Tests

`TestFarewellAddressesName` in `greeting_test.go` pins `Farewell("Ada")` to `Goodbye, Ada!`.
The empty and whitespace cases stay covered by `TestComposeFarewell`.

## Merge danger

**Door:** two-way
**Blast radius:** services/api
