Fixed: `go test ./...` failed with "directory prefix . does not contain main module" because the repo had no `go.mod`.
I added a root `go.mod` (`module glyph-demo-greet`, `go 1.26`) and committed it as `fix: add root go.mod so go test ./... finds a main module`.
`lym gate test --gate darn-write` now passes: `TestFormatGreeting` ran and passed.

Left: nothing from the report.
Note: the decision record is empty, so it neither makes nor forbids the choice to add a module file at the repo root.
