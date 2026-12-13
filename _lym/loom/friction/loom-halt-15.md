loom halted failed at Darn-Write

```
shedadapters: Darn-Write (seats): seat run: seatengine: seat "darn": start: shuttle: tenter refused the start: lym tenter: config /home/knatte/Code/lym-test-LYMHUB/_bolt/_tenter is not approved; run tenter approve from a terminal outside tenter, so no session starts under it; way forward: for a config not approved or a layer missing since its approval, review and approve it with `TENTER_CONFIG_DIR=/home/knatte/Code/lym-test-LYMHUB/_bolt/_tenter lym tenter approve` from your own terminal, outside tenter; for any other refusal, fix what tenter names
```

producer: Darn-Write
state: failed
anomaly: producer-hard-failure
history_entries: 5
trace_file: /home/knatte/Code/lym-test-LYMHUB/dummy-r2-greet/.lym/logs/trace-20261213T184034Z-b9452de55181962e-2550464.log

history:
- Preflight / done / 2026-12-13T15:12:47Z
- Record-Write / done / 2026-12-13T15:12:47Z
- Drift-Baseline / skipped / 2026-12-13T15:12:47Z
- Drift-Await / skipped / 2026-12-13T15:12:47Z
- Drift-Expect / skipped / 2026-12-13T15:12:48Z
