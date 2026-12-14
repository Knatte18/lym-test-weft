loom halted failed at Darn-Write

```
shedadapters: Darn-Write (seats): seat run: seatengine: seat "darn": start: shuttle: start: shuttle: the provider never became ready — run dir /home/knatte/Code/lym-test-LYMHUB/dummy-r2-greet/.lym/shuttle/cb2f122424aeb8c67dba1b70012f28f9, strand "c16f417bb589737e61dc7a8aa5dd92fb", outcome "died"; the last pane capture was saved to startup-capture.txt; the strand was removed: shuttle: deliver the prompt after loading skills: shuttle: the session is not idle: strand "c16f417bb589737e61dc7a8aa5dd92fb": the session's process is gone; retry once the session is idle. The pane's last lines:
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
✻ Worked for 2s · done 13:51
───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────── lyt:dummy-r2-greet:darn ─
❯ 
───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
  ⏵⏵ bypass permissions on (shift+tab to cycle)
```

producer: Darn-Write
state: failed
anomaly: transient-stop
history_entries: 5
trace_file: /home/knatte/Code/lym-test-LYMHUB/dummy-r2-greet/.lym/logs/trace-20261214T124827Z-eaea46b39ef7c06c-71911.log

history:
- Preflight / done / 2026-12-13T15:12:47Z
- Record-Write / done / 2026-12-13T15:12:47Z
- Drift-Baseline / skipped / 2026-12-13T15:12:47Z
- Drift-Await / skipped / 2026-12-13T15:12:47Z
- Drift-Expect / skipped / 2026-12-13T15:12:48Z
