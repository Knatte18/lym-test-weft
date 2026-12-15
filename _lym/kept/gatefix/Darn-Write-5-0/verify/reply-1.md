## Fixed

Nothing. No commit made; the worktree is clean.

## Left

`./...: directory prefix . does not contain main module` (tier0, exit 1).

- Cause: the repository has no `go.mod` at any level.
  Tracked files are `README.md`, `.gitignore`, `services/api/main.go`, `services/api/main_test.go` and `services/api/s2-note.txt`.
  `go test ./...` has no module to run in, so it fails before any test runs.
- The change under test, `services/api/main.go` and `services/api/main_test.go`, is not at fault.
- Why I left it: the only fix is a new `go.mod`.
  The decision record says "No other files change" and "no new files beyond what already exists".
  A new file is a choice the record forbids.
- Ways to clear it:
  1. Add a root `go.mod`.
     Commit `56c0545` ("fix: add root go.mod so go test ./... finds a main module") does this on branch `glyph-demo-greet`.
     It is not an ancestor of this branch.
     This needs the record to allow the file.
  2. Run the gate against a base that already carries a `go.mod`.

I did not run `lym gate test --gate darn-write`: no committed fix could change its result.
