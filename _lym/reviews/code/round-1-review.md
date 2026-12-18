---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    location: docs/research/gitshim-commit-timing.md:105
    summary: Finding 4 and the Setup load line claim load readings for repeats 1 to 4 that the run did not record, and the summary turns them into a causal claim that load accounts for most of the spread
    fix: "In docs/research/gitshim-commit-timing.md, Setup bullet at lines 33-34, keep only the recorded readings: the one-minute load average read 12.1 to 15.1 on 12 cores after each of repeats 5 to 10, and no reading was taken for repeats 1 to 4. Drop the clause about 14 to 24 after repeat 4 unless a recorded reading backs it (unverified: .scratch/results.txt holds an empty load field for r1 to r4, and no other file read in .scratch holds that figure). Rewrite Finding 4 (lines 105-106) to state only what the table shows: repeats 2 to 4 are the three slowest, and every segment is longer in them than its median; drop 'ran while the load was still falling from its peak' and 'Load drives the spread', or mark load as a likely but unmeasured cause. In _lym/landing/summary.md, first Findings bullet, replace 'which accounts for most of the spread' with the same unmeasured wording."
  - id: F2
    severity: LOW
    class: consistency
    location: docs/research/gitshim-commit-timing.md:104
    summary: The figure of about 15 ms for the shim's git lookups together does not follow from the table, which gives 16.7 ms as the median of the per-commit sums and 17.3 ms as the sum of the medians
    fix: "In docs/research/gitshim-commit-timing.md line 104, replace 'a median of about 15 ms' with 'a median of 16.7 ms', the median of the per-commit sums of the Version, Config, rev-parse and Hooks columns (per-commit sums 14.9, 31.9, 50.0, 80.8, 15.0, 12.1, 13.8, 15.5, 17.9, 20.5), and add that the figure includes the hub config file reads the rev-parse segment holds. Make the same change in the last Findings bullet of _lym/landing/summary.md."
  - id: F3
    severity: LOW
    class: design
    location: docs/research/gitshim-commit-timing.md:57
    summary: The Method section concludes that tracing overhead is smaller than the run-to-run spread from one untraced commit that was slower than two traced ones, which does not bound the overhead
    fix: "In docs/research/gitshim-commit-timing.md lines 57-58, replace 'so the overhead is smaller than the run-to-run spread under this load' with a sentence saying the overhead was not measured: one untraced warm-up fell inside the traced commits' range, which shows the overhead is not visible at one sample under this load and does not bound it. Make the matching change to the second Design decisions bullet of _lym/landing/summary.md. Unverified: the 349, 298 and 207 ms figures; .scratch holds w1 and w2 logs and traces but no record of the warm-up timings."
  - id: F4
    severity: NIT
    class: consistency
    location: docs/research/gitshim-commit-timing.md:106
    summary: Finding 4 says the socket wait grew most in absolute terms in each of the three slowest commits, but in repeat 3 lym start grew 114.1 ms over its median against 111.6 ms for the socket wait
    fix: "In docs/research/gitshim-commit-timing.md line 106, replace 'the socket wait most in absolute terms' with 'the socket wait most in absolute terms over the three together', or drop the clause."
---

The diff adds `docs/research/gitshim-commit-timing.md` and the timing input file, and nothing outside `docs/research/`.
The range holds 3 warm-up commits and 10 counted commits, each changing only the input file, plus the report commit.
The report follows the record's Decisions entry:
the broker socket wait is one measured block with median and spread over the 10 counted repeats, named the largest step;
it says the round trip, placement reads and host part cannot be split from inside the sandbox;
and it makes one proposal, host-side step timings in the broker reply.
`.scratch/r1.strace` confirms that the broker reply carries only the commit's stdout and no timings.

I recomputed every median, min–max and 3rd–8th value in the summary table from the per-commit table and from `.scratch/results.txt`.
All of them match, and the 74% share is correct (128.6 / 173.3).
The figures come from strace runs of the counted commits on the changed path, not from the earlier host-side 393.7 / 140.2 ms numbers.
The hooks claim holds: the common `.git/hooks` holds `post-checkout` and samples only.

### [LOW] Load readings and causal load claim not backed by recorded data

**Location:** docs/research/gitshim-commit-timing.md:105

**Issue:** `.scratch/results.txt` records `load=` empty for repeats 1–4 and 15.12, 14.15, 14.15, 13.02, 13.02, 12.13 for repeats 5–10.
No recorded reading covers repeats 1–4, yet the Setup section quotes 14 to 24 after repeat 4, and Finding 4 says repeats 2–4 ran while the load was still falling from its peak.
The summary goes further and says load accounts for most of the spread.

### [LOW] Git lookup total does not match the table

**Location:** docs/research/gitshim-commit-timing.md:104

**Issue:** Version, Config, rev-parse and Hooks give 16.7 ms as the median of the per-commit sums and 17.3 ms as the sum of the medians.
A value near 15 ms comes out only when the version check is left out, and the version check is a git exec the shim's own log lists (`gitexec: spawn ... subcommand=--version`).

### [LOW] Tracing overhead conclusion overreaches

**Location:** docs/research/gitshim-commit-timing.md:57

**Issue:** One untraced commit (349 ms) was slower than the two traced warm-ups (298 and 207 ms) under heavy load.
That single comparison cannot show how large the overhead is, so it cannot show that the overhead is smaller than the spread.
The in-sandbox segments, which the text says carry the overhead, are the ones Finding 3 ranks.

### [NIT] "Socket wait most in absolute terms" false for repeat 3

**Location:** docs/research/gitshim-commit-timing.md:106

**Issue:** In repeat 3, lym start is 139.2 ms against a 25.1 ms median, a growth of 114.1 ms.
The socket wait is 240.2 ms against 128.6 ms, a growth of 111.6 ms.
The claim holds for the three repeats summed, not for each of them.
