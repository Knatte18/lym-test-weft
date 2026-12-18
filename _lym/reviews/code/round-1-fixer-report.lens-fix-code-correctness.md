```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix's change set (docs and summary text only, no code) through the fix-code-correctness lens.

I recomputed every figure the fix added or changed from the per-commit table. No code, signature or test changed, so there are no callers or tests to run.

- **16.7 ms:** the per-commit sums of Version, Config, rev-parse and Hooks are 14.9, 31.9, 50.0, 80.8, 15.0, 12.1, 13.8, 15.5, 17.9 and 20.5. Sorted, the 5th and 6th values are 15.5 and 17.9, so the median is 16.7. It is correct in both files.
- **12.1 to 15.1 load:** this matches the recorded 15.12, 14.15, 14.15, 13.02, 13.02 and 12.13 for repeats 5 to 10.
- **Finding 4:** in repeats 2, 3 and 4, every segment and the whole commit exceed their medians.
  - Socket-wait growth over the median across the three is 57.6 + 111.6 + 262.9 = 432.1 ms.
  - lym-start growth is 51.3 + 114.1 + 39.2 = 204.6 ms.
  - The revised "over the three together" wording therefore holds, and it is the largest growth of any segment.
- **F3 wording:** "one sample shows no visible overhead ... not measured ... does not bound it" matches the data. The 349 ms commit was slower than both the 298 and 207 ms traced commits. The wording also avoids the review's incorrect claim that the untraced commit "fell inside" the traced range.

Finding:

- **LOW** — `docs/research/gitshim-commit-timing.md`, Findings item 3: "and the most load-sensitive one, up to 139.2 ms."
  - It still presents load as the cause of lym-start's variation, which the fix now calls unmeasured: Finding 4 says "Other load ... likely cause; it was not measured for these repeats".
  - The 139.2 ms value is repeat 3, which has no load reading.
  - Suggested change: "the most variable one" or "the widest spread".
  - Evidence: the sentence is in the fixer's context, in the item 3 text the fix left unchanged.

Tool calls: none. My context already held every figure I needed.

Throwaway repositories created: none.
