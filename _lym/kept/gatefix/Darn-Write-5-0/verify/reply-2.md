No fix made; the worktree has no code change and no commit.

Left: `pattern ./...: directory prefix . does not contain main module or its selected dependencies` (tier0).

- The tree has no `go.mod`, so `go test ./...` has no main module to run in. `services/api/main.go` and `services/api/main_test.go` compile no differently than before.
- The only fix is to add a `go.mod`. The decision record's goal says "No other files change. No new packages, no new files beyond what already exists." Under the rules, the record wins over a finding it forbids fixing.
- Two ways to clear it:
  1. The operator or parent adds a `go.mod` at the repository root, or at `services/api` with the gate pointed there, and amends the record's file restriction to allow it.
  2. The gate for this task runs from a checkout that already holds a `go.mod`.
  History shows earlier commits such as `56c0545` ("fix: add root go.mod so go test ./... finds a main module") added one in other scenarios.
