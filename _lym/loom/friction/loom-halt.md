loom halted blocked at Darn-Write

```
# Stopped: services/api farewell tests need a go.mod the change forbids The farewell path is complete in three commits on this branch: `defaultName` is extracted and `ComposeGreeting` calls it, `ComposeFarewell` returns `Goodbye, <name>!` through the same helper, and a table-driven `TestComposeFarewell` covers the three cases `TestComposeGreeting` covers while `main()` prints both lines. ## Why it stopped The requirement contradicts itself. It asks that every step pass `go test ./...`, and it says no other files change and no new files are added. This branch holds no `go.mod` at any level, so `go test ./...` fails before any test runs with `pattern ./...: directory prefix . does not contain main module or its selected dependencies`. Only a new root `go.mod` makes the tests runnable, and the requirement forbids it. The main branch later added a root `go.mod` in `56c0545`, which is not an ancestor of this branch. ## Way forward Record a decision amending the requirement, choosing one of: - allow a root `go.mod` as its own commit, such as a copy of the one in `56c0545`; - accept the failure as a problem of the base and leave it unfixed. Then resume the change. ## Merge danger **Door:** two-way **Blast radius:** `services/api`; way forward: record the answer with "lym loom decision add", then run "lym loom resume"; once the task's scope is closed, record the call instead as a ruling with "lym loom decision rule", saying the scope is closed and filing only work the run does not do as a board note in the task's project, then run "lym loom resume"
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/lym-test-LYMHUB/r4-crash-hub/.lym/logs/trace-20261215T111008Z-fbdf58530ed2bb88-3623693.log

history:
- Preflight / done / 2026-12-15T11:10:07Z
- Record-Write / done / 2026-12-15T11:10:08Z
- Drift-Baseline / skipped / 2026-12-15T11:10:08Z
- Drift-Await / skipped / 2026-12-15T11:10:08Z
- Drift-Expect / skipped / 2026-12-15T11:10:08Z
- Darn-Write / stuck / 2026-12-15T12:45:14Z
