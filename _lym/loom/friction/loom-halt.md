loom halted failed at Darn-Write

```
shedadapters: Darn-Write (seats): seat run: seatengine: seat "darn": start: shuttle: the tenter policy lets the tent read /home/knatte/.local/state/lym/lym-credentials, /home/knatte/.local/state/lym/lym-credentials/credentials.json, /home/knatte/.local/state/lym/lym-credentials/migration.lock, /home/knatte/.local/state/lym/lym-credentials/slack.json, where lym or gh keeps GitHub or Slack tokens, so no session starts under it; way forward: for /home/knatte/.local/state/lym/lym-credentials, /home/knatte/.local/state/lym/lym-credentials/credentials.json, /home/knatte/.local/state/lym/lym-credentials/migration.lock, /home/knatte/.local/state/lym/lym-credentials/slack.json, grant no path that covers it in /home/knatte/Code/lym-test-LYMHUB/_bolt/_tenter/grants.yaml, then approve the policy with `TENTER_CONFIG_DIR=/home/knatte/Code/lym-test-LYMHUB/_bolt/_tenter lym tenter approve` from your own terminal, outside tenter
```

producer: Darn-Write
state: failed
anomaly: producer-hard-failure
history_entries: 5
trace_file: /home/knatte/Code/lym-test-LYMHUB/dummy-r2-greet/.lym/logs/trace-20261213T151247Z-20b09827956b9105-3534568.log

history:
- Preflight / done / 2026-12-13T15:12:47Z
- Record-Write / done / 2026-12-13T15:12:47Z
- Drift-Baseline / skipped / 2026-12-13T15:12:47Z
- Drift-Await / skipped / 2026-12-13T15:12:47Z
- Drift-Expect / skipped / 2026-12-13T15:12:48Z
