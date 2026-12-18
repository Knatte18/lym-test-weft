# Add Praise to services/api

Adds `Praise(name string) string` to `services/api/greeting.go`.
It returns `Great job, <name>!`.

`Praise` uses `name` as given.
Unlike `ComposeWelcome`, it does not substitute a default for an empty or whitespace-only name, so `Praise("")` returns `Great job, !`.
The added `TestPraiseAddressesName` in `services/api/greeting_test.go` covers one case, `Praise("Ada")`.

Nothing was run by hand.
Run `go test ./services/api` to check the new test.

## Merge danger

**Door:** two-way
**Blast radius:** api
