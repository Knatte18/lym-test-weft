loom halted failed at Darn-Write

```
shedadapters: Darn-Write (seats): seat run: seatengine: seat "darn": start: shuttle: start: shuttle: the provider never became ready — run dir /home/knatte/Code/lym-test-LYMHUB/dummy-r2-greet/.lym/shuttle/78ba99acaf9394999f0fd557e15a3ffc, strand "3fc5ee10cca081e6b879d0a21dbfa36f", outcome "died"; the last pane capture was saved to startup-capture.txt; the strand was removed: shuttle: deliver the prompt after loading skills: shuttle: the session is not idle: strand "3fc5ee10cca081e6b879d0a21dbfa36f": the session's process is gone; retry once the session is idle. The pane's last lines:
 ▝▝   ▝▝   ~/Code/lym-test-LYMHUB/dummy-r2-greet
❯ Load these skills now, all in this one turn, with one Skill tool call each, in this order: scribe:prose, scribe:code-quality, scribe:testing. Do nothing
  else, and reply only ok followed by the skill names in order.
● Skill(scribe:prose)
  ⎿  Loaded skill
● Skill(scribe:code-quality)
  ⎿  Loaded skill
● Skill(scribe:testing)
  ⎿  Loaded skill
● ok scribe:prose, scribe:code-quality, scribe:testing
✻ Cooked for 3s · done 18:53
───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────── lyt:dummy-r2-greet:darn ─
❯ 
───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
  ⏵⏵ bypass permissions on (shift+tab to cycle)
```

producer: Darn-Write
state: failed
anomaly: transient-stop
history_entries: 7
trace_file: /home/knatte/Code/lym-test-LYMHUB/dummy-r2-greet/.lym/logs/trace-20261214T174959Z-ae1ef173e34c53ae-2321863.log

history:
- Preflight / done / 2026-12-13T15:12:47Z
- Record-Write / done / 2026-12-13T15:12:47Z
- Drift-Baseline / skipped / 2026-12-13T15:12:47Z
- Drift-Await / skipped / 2026-12-13T15:12:47Z
- Drift-Expect / skipped / 2026-12-13T15:12:48Z
- Darn-Write / stuck / 2026-12-14T13:12:09Z
- Darn-Write / stuck / 2026-12-14T17:49:58Z
