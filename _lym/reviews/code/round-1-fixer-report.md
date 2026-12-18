---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed text said the untraced warm-up fell inside the traced commits' range; 349 ms is above the traced 298 and 207 ms, so the report says one sample shows no visible overhead and that the overhead was not measured and is not bounded."
  - id: F4
    disposition: fixed
---

## Changes

- `fd54b1c` fixes F1 to F4, which share two files, in `docs/research/gitshim-commit-timing.md` and `_lym/landing/summary.md`.
  The summary is a record outside the commit.
  - F1: the Setup bullet keeps only the recorded readings, 12.1 to 15.1 for repeats 5 to 10, and says none was taken for repeats 1 to 4.
    Finding 4 states only what the table shows and names load as a likely, unmeasured cause.
    The summary's first Findings bullet says the same.
  - F2: the git lookup total reads 16.7 ms, the median of the per-commit sums, with the hub config reads named, in the doc and the summary.
  - F3: fixed differently, as the front matter says.
    The doc's Method section and the summary's second Design decisions bullet say the overhead was not measured.
  - F4: Finding 4 says the socket wait grew most in absolute terms over the three together.
- `9ebd0ad` is a follow-up to F1 that the self-check found.
  Finding 3 still called lym start the most load-sensitive step, a causal claim with no reading behind it for repeat 3.
  It now says the step with the largest maximum inside the sandbox.
- `lym loom validate-description` passes on the summary.
- No code or test changed, so no test was red-checked.
  `lym loom lint-comments` linted nothing: the hub has no Go gate config.

## Self-check

- fix-code-correctness, LOW, fixed: Finding 3 "most load-sensitive" claim, changed in `9ebd0ad`.
- fix-code-consistency, LOW, fixed: the same claim, merged with the line above.
- fix-proposal, LOW, fixed: the same claim, merged with the line above.
  Its note that the max-to-median ratios of lym start and the shim tail are too close to rank led to the "largest maximum" wording.

All three forks returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
