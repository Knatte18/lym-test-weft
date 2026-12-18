# services/api: add a Praise helper

Adds `Praise(name string) string` to `services/api/greeting.go`, which returns `Great job, <name>!`.
A test in `services/api/greeting_test.go` pins the output for a plain name.

`Praise` uses `name` as given, with no fallback to `world` for an empty or whitespace name,
since only the plain `Great job, <name>!` form is asked for.

## Merge danger

**Door:** two-way
**Blast radius:** services/api
