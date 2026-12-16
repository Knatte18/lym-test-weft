loom halted failed at Darn-Write

```
loop-exited: loop d7a5d13254bd88a6 ended without an envelope; its output is in /home/knatte/Code/lym-test-LYMHUB/daily-greet/.lym/shed/daily-greet/steps/loop.log; step Drift-Baseline was in flight under trace c4acac3fbd7d01c1, and the status file now reads Darn-Write; loop exit: lym shed: loop d7a5d13254bd88a6 received signal terminated and ends without an envelope | lym shed: loop d7a5d13254bd88a6 process 1630985 exited: signal: terminated; loop log: time=2026-12-16T11:31:14.828+01:00 level=WARN msg="shed: loop received a terminating signal and ends without an envelope" trace=2b9eced5953f195f loop_id=d7a5d13254bd88a6 signal=terminated; step stderr: time=2026-12-16T11:25:47.673+01:00 level=WARN msg="shuttle: session state disagrees" trace=c4acac3fbd7d01c1 strandGUID=216ca7ea659a5ed9e94f19b7fc6040f1 loop=running state=idle-done cause=done stands=loop; left runs whose output files all exist: lyt:daily-greet:darn
status error: shedverbs: step Darn-Write interrupted (loop-exited); way forward: read loop.trace_copy and loop.stderr_path, apply the interrupted rule under loop.interrupt_policy, then re-run lym shed step daily-greet --until-stop
```

producer: Darn-Write
state: failed
anomaly: interrupted-stop
history_entries: 5
trace_file: /home/knatte/Code/lym-test-LYMHUB/daily-greet/.lym/logs/trace-20261216T102424Z-c4acac3fbd7d01c1-1631186.log

history:
- Preflight / done / 2026-12-16T10:24:23Z
- Record-Write / done / 2026-12-16T10:24:24Z
- Drift-Baseline / skipped / 2026-12-16T10:24:24Z
- Drift-Await / skipped / 2026-12-16T10:24:24Z
- Drift-Expect / skipped / 2026-12-16T10:24:25Z
