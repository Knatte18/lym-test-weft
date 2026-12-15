loom halted blocked at Darn-Write

```
Darn-Write (seats): the chair's session timed out and was stopped; elapsed 3h0m2s, limit 3h0m0s, last session state dead (cause process-gone); way forward: run lym loom resume, which starts the row over in a fresh session
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/lym-test-LYMHUB/glyph-closed-probe/.lym/logs/trace-20261215T150918Z-b051753c814ef302-944611.log

history:
- Preflight / done / 2026-12-15T14:43:46Z
- Record-Write / done / 2026-12-15T14:43:46Z
- Drift-Baseline / skipped / 2026-12-15T14:43:47Z
- Drift-Await / skipped / 2026-12-15T14:43:47Z
- Drift-Expect / skipped / 2026-12-15T14:43:47Z
- Darn-Write / stuck / 2026-12-15T18:09:22Z
