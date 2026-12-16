1. The question the next judge must answer

Why is the tenter start check (`/home/knatte/go/bin/lym tenter run ...`, spawned by tenting for the darn seat of run `closed-reach`) killed by a signal about 30 seconds after it starts, in both attempts, when the binary exists and is executable? Is the kill a timeout or memory-cap kill imposed by lym, and what change settles it? The stop's own hint ("make the lym binary runnable") does not match the facts read so far.

2. The facts, each with a pointer

- The stop envelope: `_lym/shed/closed-reach/drive-reports/drive-envelope-20261216-104458-5695.json`. Kind `producer`, current producer `Darn-Write`, `transient` empty, `stop` error, error text ends "signal: killed; way forward: make the lym binary /home/knatte/go/bin/lym runnable".
- Shed driver report: `_lym/shed/closed-reach/drive-reports/drive-report-20261216-104458-355b.md`, reason is the same error; "no rule settles the stop".
- Trace copy `.lym/shed/closed-reach/steps/bafc50f2156ee983.trace.log`:
  - line 11: tenting spawns the check at 10:44:26.604 with exe `/home/knatte/go/bin/lym` and args `tenter run ...`, dir `closed-reach`.
  - line 12: "the check of a tenter start ended" at 10:44:58.312, `error="signal: killed"`. About 31.7 s after spawn.
  - line 18: "shed: step refused", kind `producer`, same error text.
- Stderr copy `.lym/shed/closed-reach/steps/bafc50f2156ee983.stderr.log`: only the refused line (line 1), no additional stderr from the check.
- Driver log `.lym/loom/driver.log`:
  - line 1: the earlier attempt, trace `23afaf47c305d182`. Spawn at 10:42:49.103 (in trace copy of that attempt, not read in full), ended at 10:43:19.135 with `signal: killed`. About 30 s after spawn.
  - line 2: the tackler's own start (trace `f8cfe3708f593539`) failed with the same `signal: killed` at 10:43:54.888, so the tackler itself never started. The driver then handed the run back.
- Binary check (read-only `stat` and `ls`): `/home/knatte/go/bin/lym` is a regular file, 100935680 bytes, mode 775, owner knatte, mtime 2026-12-16 10:33, directory `/home/knatte/go/bin` is 775 owned by knatte. So the binary is present and executable.
- Both failed checks ran about 30 s before the kill (10:42:49 to 10:43:19, and 10:44:26 to 10:44:58), so the kill looks systematic, not random.

3. What you ruled out, and how

- Missing or non-executable binary: ruled out by `stat` and `ls -l` above. The mtime (10:33) is before both attempts.
- A one-off transient: the envelope has `transient` empty, and two separate attempts show the same kill at about the same elapsed time.
- A failure in the tackler's own prompt or run: the tackler's start (driver.log line 2) failed at the same check, so no agent output exists to read.
- Not checked: the tenting code that sets the kill timeout (the source of the lym binary was not read), the system log for an OOM kill, and whether the `find` probe in the check (which walks several directories, including `lym-test/.git/objects`, which has 51 fan-out directories) is what runs past the limit. I did not read lym source, and did not run any lym verb.

4. Hypothesis (unverified)

Hypothesis, not established: lym's tenting kills the `tenter run` check when it exceeds a fixed time limit of about 30 seconds (a timeout kill rather than a missing-binary failure), and the check's filesystem probe is slow here. Another possibility is a memory-cap kill of the check. The stop text's "make the binary runnable" hint is probably a generic message for any `signal: killed`. Settling this needs someone to read the tenting timeout and memory-cap code, and the system log for the kill, which is outside what I may read or change here.
