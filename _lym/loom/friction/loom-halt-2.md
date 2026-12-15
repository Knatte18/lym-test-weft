loom halted blocked at Darn-Write

```
Darn-Write (seats): the chair's session timed out and was stopped; elapsed 3h22m36s, limit 3h0m0s, last session state dead (cause process-gone); way forward: run lym loom resume, which starts the row over in a fresh session
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 7
trace_file: /home/knatte/Code/lym-test-LYMHUB/glyph-demo-greet/.lym/logs/trace-20261215T110256Z-5a0400f7b08e4728-3495347.log

history:
- Preflight / done / 2026-12-15T10:45:05Z
- Record-Write / done / 2026-12-15T10:45:05Z
- Drift-Baseline / skipped / 2026-12-15T10:45:06Z
- Drift-Await / skipped / 2026-12-15T10:45:06Z
- Drift-Expect / skipped / 2026-12-15T10:45:06Z
- Darn-Write / stuck / 2026-12-15T11:02:56Z
- Darn-Write / stuck / 2026-12-15T14:25:33Z
