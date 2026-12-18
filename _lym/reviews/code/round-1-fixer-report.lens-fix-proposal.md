```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals for F1–F4 as the fixer applied them.

Checks that held:
- **F2:** I recomputed all ten per-commit sums of Version, Config, rev-parse and Hooks. They match the review. The sorted middle pair is 15.5 and 17.9, so the median is 16.7 and the new text is right.
- **F4:** Over repeats 2 to 4, the socket wait grew about 432 ms over its median. lym start grew about 205 ms and no other segment grew more. "Over the three together" is correct. Every segment in repeats 2 to 4 is longer than its median, and repeats 2 to 4 are the three slowest.
- **F1:** The recorded readings 15.12, 14.15, 13.02 and 12.13 give "12.1 to 15.1". The 14 to 24 clause is gone.
- **F3:** The fixer did not copy the review's "fell inside the traced commits' range". That phrase is false, since 349 ms is above both 298 and 207. The fixer's "one sample shows no visible overhead" holds.

Finding:

1. **LOW** — `docs/research/gitshim-commit-timing.md`, Finding 3: "the most load-sensitive one, up to 139.2 ms".
   - This line is untouched, and it carries the causal load claim that F1 removed from Finding 4. The text now says load was not measured for repeats 1 to 4, which includes the repeat that produced 139.2 ms, so the claim is stale.
   - The ranking is also not clear from the table. The ratio of max to median is 5.55 for lym start (139.2/25.1) and 5.52 for the shim tail (11.6/2.1), a difference too small to rank them.
   - The reviewer's F1 fix did not name this line, but it follows from F1. Suggested wording: "and the one with the largest absolute maximum, up to 139.2 ms".

Throwaway repositories created: none.

Tool calls beyond context: none.
