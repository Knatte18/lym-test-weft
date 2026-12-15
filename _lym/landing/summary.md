# Stopped: services/api farewell tests need a go.mod the change forbids

The farewell path is complete in three commits on this branch:
`defaultName` is extracted and `ComposeGreeting` calls it,
`ComposeFarewell` returns `Goodbye, <name>!` through the same helper,
and a table-driven `TestComposeFarewell` covers the three cases `TestComposeGreeting` covers while `main()` prints both lines.

## Why it stopped

The requirement contradicts itself.
It asks that every step pass `go test ./...`, and it says no other files change and no new files are added.
This branch holds no `go.mod` at any level, so `go test ./...` fails before any test runs with
`pattern ./...: directory prefix . does not contain main module or its selected dependencies`.
Only a new root `go.mod` makes the tests runnable, and the requirement forbids it.
The main branch later added a root `go.mod` in `56c0545`, which is not an ancestor of this branch.

## Way forward

Record a decision amending the requirement, choosing one of:

- allow a root `go.mod` as its own commit, such as a copy of the one in `56c0545`;
- accept the failure as a problem of the base and leave it unfixed.

Then resume the change.

## Merge danger

**Door:** two-way
**Blast radius:** `services/api`
