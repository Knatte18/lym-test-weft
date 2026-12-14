loom halted failed at Darn-Write

```
shedadapters: Darn-Write (seats): seat run: seatengine: seat "darn": start: shuttle: start: shuttle: the provider never became ready — run dir /home/knatte/Code/lym-test-LYMHUB/dummy-r2-greet/.lym/shuttle/9c352b1749041a1cd929323eadaf9537, strand "43f9e6bc351f2983959bb5e1870784ba", outcome "died"; the last pane capture was saved to startup-capture.txt; the strand was removed; no session-start line in the events file /home/knatte/Code/lym-test-LYMHUB/dummy-r2-greet/.lym/shuttle/9c352b1749041a1cd929323eadaf9537/events.jsonl. The pane's last lines:
knatte@Neve:~/Code/lym-test-LYMHUB/dummy-r2-greet$ . '/home/knatte/.local/state/lym/reed-launch/9f5fe805/43f9e6bc351f2983959bb5e1870784ba.sh'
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
trace_file: /home/knatte/Code/lym-test-LYMHUB/dummy-r2-greet/.lym/logs/trace-20261214T072729Z-a42992ddf8b90fd5-3799969.log

history:
- Preflight / done / 2026-12-13T15:12:47Z
- Record-Write / done / 2026-12-13T15:12:47Z
- Drift-Baseline / skipped / 2026-12-13T15:12:47Z
- Drift-Await / skipped / 2026-12-13T15:12:47Z
- Drift-Expect / skipped / 2026-12-13T15:12:48Z
