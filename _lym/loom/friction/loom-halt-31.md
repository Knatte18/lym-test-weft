loom halted blocked at Darn-Write

```
# Stopped: default-name greeting is overtaken by Greeting on main This change is stopped before review: the request it implements is out of date against the parent branch. ## What the request asks Extend the `FormatGreeting` helper in `services/api` so an empty name falls back to "friend", keep one exported greeting function, add a table-driven test, and call the helper from `main.go`. ## What overtook it - 47e693a on the parent branch added `services/api/greeting.go` with an exported `Greeting(name string) string`.   It falls back to "world" on an empty or whitespace-only name, `main` prints `Greeting("")`, and `TestGreeting` covers it in a table.   The same commit added `services/api/go.mod`, so `services/api` is its own module. - c0226c2 added `ShoutGreeting`, a second exported helper built on `Greeting`, whose test pins the "world" fallback. - No `FormatGreeting` exists on the parent branch.   The branch's commit 536f1b9 adds one to `main.go` next to `Greeting`, a duplicate with a different default, and its `main.go` edit conflicts with the parent's.   Commit ad7ff0a adds a root `go.mod` that the nested `services/api/go.mod` now makes redundant for this package. ## Decision needed One of: - drop `FormatGreeting` and change `Greeting`'s fallback from "world" to "friend", updating `TestGreeting` and `TestShoutGreeting`; - keep "world" and close the request as done by 47e693a; - another scope. The answer also settles whether the root `go.mod` from ad7ff0a stays. Way forward: record the answer as an amendment to the request, then resume the change. ## Merge danger **Door:** two-way **Blast radius:** api; way forward: record the answer with "lym loom decision add", then run "lym loom resume"; once the task's scope is closed, record the call instead as a ruling with "lym loom decision rule", saying the scope is closed and filing only work the run does not do as a board note in the task's project, then run "lym loom resume"
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/lym-test-LYMHUB/dummy-r2-greet/.lym/logs/trace-20261214T131118Z-c6a6797bb48946c2-659298.log

history:
- Preflight / done / 2026-12-13T15:12:47Z
- Record-Write / done / 2026-12-13T15:12:47Z
- Drift-Baseline / skipped / 2026-12-13T15:12:47Z
- Drift-Await / skipped / 2026-12-13T15:12:47Z
- Drift-Expect / skipped / 2026-12-13T15:12:48Z
- Darn-Write / stuck / 2026-12-14T13:12:09Z
