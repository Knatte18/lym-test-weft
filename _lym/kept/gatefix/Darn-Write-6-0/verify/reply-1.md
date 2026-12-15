## Fixed

Nothing.

## Left

- `./...` in tier0 fails with `directory prefix . does not contain main module or its selected dependencies`.
  The repository has no `go.mod` anywhere, so `go test ./...` cannot run at any commit, including those before the darn writer's.
  The code in `services/api/main.go` and `services/api/main_test.go` is not at fault.
- Clearing it means adding a `go.mod` (a new file) or changing the gate's test command.
  The decision record's goal says "No other files change. No new packages, no new files", so adding one is not mine to choose.
  The other way is to point the gate at a module root that holds a `go.mod`.
- I made no commits, and the worktree is clean.
