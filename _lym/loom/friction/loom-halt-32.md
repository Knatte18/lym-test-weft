loom halted failed at Darn-Write

```
shedadapters: Darn-Write (seats): seat run: seatengine: seat "darn": start: shuttle: start: shuttle: the provider never became ready — run dir /home/knatte/Code/lym-test-LYMHUB/dummy-r2-greet/.lym/shuttle/39b741726a087dee23af7173eb56d35a, strand "6756281a57bfc35106f396f38042c682", outcome "died"; the last pane capture was saved to startup-capture.txt; the strand was removed: shuttle: deliver the prompt after loading skills: shuttle: the session is not idle: strand "6756281a57bfc35106f396f38042c682": the session's process is gone; retry once the session is idle. The pane's last lines:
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
✻ Cogitated for 2s · done 14:32
───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────── lyt:dummy-r2-greet:darn ─
❯ 
───────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
  ⏵⏵ bypass permissions on (shift+tab to cycle)
```

producer: Darn-Write
state: failed
anomaly: transient-stop
history_entries: 6
trace_file: /home/knatte/Code/lym-test-LYMHUB/dummy-r2-greet/.lym/logs/trace-20261214T132847Z-1affe17d42febd00-890351.log

history:
- Preflight / done / 2026-12-13T15:12:47Z
- Record-Write / done / 2026-12-13T15:12:47Z
- Drift-Baseline / skipped / 2026-12-13T15:12:47Z
- Drift-Await / skipped / 2026-12-13T15:12:47Z
- Drift-Expect / skipped / 2026-12-13T15:12:48Z
- Darn-Write / stuck / 2026-12-14T13:12:09Z
