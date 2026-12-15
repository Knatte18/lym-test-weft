loom halted failed at Darn-Write

```
shedadapters: Darn-Write (seats): seat run: seatengine: seat "darn": start: shuttle: resolve the tenter the session starts in: tenting: the policy in /home/knatte/Code/lym-test-LYMHUB/_bolt/_tenter/grants.yaml declares the placeholder account_dir and not login_file, so it would hand the provider the stand-in login of the account's config directory; way forward: from a host shell, copy internal/tenting/agentpolicy/grants.yaml of the loomyard repository, at the commit the running lym was built from, to the hub's _tenter/grants.yaml, /home/knatte/Code/lym-test-LYMHUB/_bolt/_tenter/grants.yaml, then approve it with `TENTER_CONFIG_DIR=/home/knatte/Code/lym-test-LYMHUB/_bolt/_tenter lym tenter approve`
```

producer: Darn-Write
state: failed
anomaly: producer-hard-failure
history_entries: 6
trace_file: /home/knatte/Code/lym-test-LYMHUB/glyph-closed-probe/.lym/logs/trace-20261215T180923Z-c46d6ffda88c841c-3419950.log

history:
- Preflight / done / 2026-12-15T14:43:46Z
- Record-Write / done / 2026-12-15T14:43:46Z
- Drift-Baseline / skipped / 2026-12-15T14:43:47Z
- Drift-Await / skipped / 2026-12-15T14:43:47Z
- Drift-Expect / skipped / 2026-12-15T14:43:47Z
- Darn-Write / stuck / 2026-12-15T18:09:22Z
