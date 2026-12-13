loom halted failed at Darn-Write

```
shedadapters: Darn-Write (seats): seat run: seatengine: seat "darn": start: shuttle: start: shuttle: the provider never became ready — run dir /home/knatte/Code/lym-test-LYMHUB/dummy-r2-greet/.lym/shuttle/1232d3cab58d9c84c17c9027e19f7317, strand "6de863abc443eaedb9de0450145d00db", outcome "died"; the last pane capture was saved to startup-capture.txt; the strand was removed; no session-start line in the events file /home/knatte/Code/lym-test-LYMHUB/dummy-r2-greet/.lym/shuttle/1232d3cab58d9c84c17c9027e19f7317/events.jsonl. The pane's last lines:
knatte@Neve:~/Code/lym-test-LYMHUB/dummy-r2-greet$ . '/home/knatte/.local/state/lym/reed-launch/9f5fe805/6de863abc443eaedb9de0450145d00db.sh'
───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
  Settings Error
  /home/knatte/Code/lym-test-LYMHUB/lym-test/.claude/settings.local.json
  └ Settings file could not be read: EACCES: permission denied, open '/home/knatte/Code/lym-test-LYMHUB/lym-test/.claude/settings.local.json'
  Files with errors are skipped entirely, not just the invalid settings.
  ❯ 1. Fix with Claude
    2. Exit and fix manually
    3. Continue without these settings
  enter to confirm · esc to cancel
```

producer: Darn-Write
state: failed
anomaly: transient-stop
history_entries: 5
trace_file: /home/knatte/Code/lym-test-LYMHUB/dummy-r2-greet/.lym/logs/trace-20261213T175858Z-c992176c2ccfebea-1869244.log

history:
- Preflight / done / 2026-12-13T15:12:47Z
- Record-Write / done / 2026-12-13T15:12:47Z
- Drift-Baseline / skipped / 2026-12-13T15:12:47Z
- Drift-Await / skipped / 2026-12-13T15:12:47Z
- Drift-Expect / skipped / 2026-12-13T15:12:48Z
