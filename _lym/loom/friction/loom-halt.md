loom halted failed at Finalize

```
loop-exited: loop b60ee9e60947d9c5 ended without an envelope; its output is in /home/knatte/Code/lym-test-LYMHUB/lyt3-daily-farewell/.lym/shed/lyt3-daily-farewell/steps/loop.log; step Finalize was in flight under trace 04efd4debb8b8bb5; loop exit: lym shed: loop b60ee9e60947d9c5 received signal terminated and ends without an envelope | lym shed: loop b60ee9e60947d9c5 process 4178669 exited: signal: terminated; loop log: time=2026-12-16T20:31:13.833+01:00 level=WARN msg="shed: loop received a terminating signal and ends without an envelope" trace=d46df1c0153f408a loop_id=b60ee9e60947d9c5 signal=terminated
status error: shedverbs: step Finalize interrupted (loop-exited); way forward: read loop.trace_copy and loop.stderr_path, apply the interrupted rule under loop.interrupt_policy, then re-run lym shed step lyt3-daily-farewell --until-stop
```

producer: Finalize
state: failed
anomaly: interrupted-stop
history_entries: 14
trace_file: /home/knatte/Code/lym-test-LYMHUB/lyt3-daily-farewell/.lym/logs/trace-20261216T192853Z-04efd4debb8b8bb5-108424.log

history:
- Preflight / done / 2026-12-16T19:22:23Z
- Record-Write / done / 2026-12-16T19:22:24Z
- Drift-Baseline / skipped / 2026-12-16T19:22:24Z
- Drift-Await / skipped / 2026-12-16T19:22:25Z
- Drift-Expect / skipped / 2026-12-16T19:22:25Z
- Darn-Write / done / 2026-12-16T19:26:10Z
- Drift-Verify / skipped / 2026-12-16T19:26:10Z
- Code-Bouncer / stuck / 2026-12-16T19:26:24Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-16T19:28:05Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-16T19:28:10Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-16T19:28:23Z
- Drift-Recheck / skipped / 2026-12-16T19:28:23Z
- Describe / done / 2026-12-16T19:28:52Z
- PR-Review / done / 2026-12-16T19:28:53Z
