loom halted blocked at Darn-Write

```
Darn-Write (seats): the chair's session timed out and was stopped; elapsed 3h0m1s, limit 3h0m0s, last session state dead (cause process-gone); way forward: run lym loom resume, which starts the row over in a fresh session
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 7
trace_file: /home/knatte/Code/lym-test-LYMHUB/dummy-r2-greet/.lym/logs/trace-20261214T144957Z-6b1fd2c62dd2d502-2874382.log

history:
- Preflight / done / 2026-12-13T15:12:47Z
- Record-Write / done / 2026-12-13T15:12:47Z
- Drift-Baseline / skipped / 2026-12-13T15:12:47Z
- Drift-Await / skipped / 2026-12-13T15:12:47Z
- Drift-Expect / skipped / 2026-12-13T15:12:48Z
- Darn-Write / stuck / 2026-12-14T13:12:09Z
- Darn-Write / stuck / 2026-12-14T17:49:58Z
