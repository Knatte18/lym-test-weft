loom halted failed at Darn-Write

```
shedadapters: Darn-Write (seats): seat run: seatengine: seat "darn": start: shuttle: start: shuttle: the provider never became ready — run dir /home/knatte/Code/lym-test-LYMHUB/dummy-r2-greet/.lym/shuttle/8b6cd949d2463fe186028a449ebf174c, strand "2e3ee353afb6aabdaa9295d17b3a8dad", outcome "died"; the last pane capture was saved to startup-capture.txt; the strand was removed; no session-start line in the events file /home/knatte/Code/lym-test-LYMHUB/dummy-r2-greet/.lym/shuttle/8b6cd949d2463fe186028a449ebf174c/events.jsonl. The pane's last lines:
knatte@Neve:~/Code/lym-test-LYMHUB/dummy-r2-greet$ . '/home/knatte/.local/state/lym/reed-launch/9f5fe805/2e3ee353afb6aabdaa9295d17b3a8dad.sh'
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
trace_file: /home/knatte/Code/lym-test-LYMHUB/dummy-r2-greet/.lym/logs/trace-20261214T111755Z-6bec34e6ade7942b-2167737.log

history:
- Preflight / done / 2026-12-13T15:12:47Z
- Record-Write / done / 2026-12-13T15:12:47Z
- Drift-Baseline / skipped / 2026-12-13T15:12:47Z
- Drift-Await / skipped / 2026-12-13T15:12:47Z
- Drift-Expect / skipped / 2026-12-13T15:12:48Z
