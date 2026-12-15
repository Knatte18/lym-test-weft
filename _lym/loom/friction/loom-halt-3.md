loom halted failed at Darn-Write

```
shedadapters: Darn-Write (seats): seat run: seatengine: seat "darn": start: shuttle: start: shuttle: the provider never became ready — run dir /home/knatte/Code/lym-test-LYMHUB/glyph-demo-greet/.lym/shuttle/79d7f272c1775edbeb8dc5cebb91ec78, strand "e503f826d6e42f313a190946f9b49188", outcome "died"; the last pane capture was saved to startup-capture.txt; the strand was removed: shuttle: deliver the prompt after loading skills: shuttle: the session is not idle: strand "e503f826d6e42f313a190946f9b49188": the session's process is gone; retry once the session is idle. The pane's last lines:
▝▜██████▀  Opus 5.5 with medium effort · Claude Ultra
 ▝▝   ▝▝   ~/Code/lym-test-LYMHUB/glyph-demo-greet
❯ Load these skills now, all in this one turn, with one Skill tool call each, in this order: scribe:prose, scribe:code-quality, scribe:testing. Do nothing else, and reply only ok followed by the skill names in order.
● Skill(scribe:prose)
  ⎿  Loaded skill
● Skill(scribe:code-quality)
  ⎿  Loaded skill
● Skill(scribe:testing)
  ⎿  Loaded skill
● ok scribe:prose, scribe:code-quality, scribe:testing
✻ Worked for 2s · done 15:28
──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────── lyt:glyph-demo-greet:darn ─
❯ 
────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
  ⏵⏵ bypass permissions on (shift+tab to cycle)
```

producer: Darn-Write
state: failed
anomaly: transient-stop
history_entries: 7
trace_file: /home/knatte/Code/lym-test-LYMHUB/glyph-demo-greet/.lym/logs/trace-20261215T142534Z-5e2b01f316c15167-652857.log

history:
- Preflight / done / 2026-12-15T10:45:05Z
- Record-Write / done / 2026-12-15T10:45:05Z
- Drift-Baseline / skipped / 2026-12-15T10:45:06Z
- Drift-Await / skipped / 2026-12-15T10:45:06Z
- Drift-Expect / skipped / 2026-12-15T10:45:06Z
- Darn-Write / stuck / 2026-12-15T11:02:56Z
- Darn-Write / stuck / 2026-12-15T14:25:33Z
