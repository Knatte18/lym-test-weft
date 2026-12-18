```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F1–F4 change set for agreement with its surroundings (the study doc and `_lym/landing/summary.md`).

Findings:

1. **LOW**: `docs/research/gitshim-commit-timing.md:90`, Finding 3: "and the most load-sensitive one, up to 139.2 ms."
   - The F1 fix removed every other causal load claim, and this one was left. It still says load causes the variation, and no load reading exists for repeats 1–4, where the 139.2 ms value falls (repeat 3).
   - Evidence: the grep over `docs` and `_lym/landing` finds this as the only remaining "load-sensitive" or "Load drives" phrase. The edited Setup bullet and Finding 4 now say load is unmeasured for those repeats.
   - Suggested wording: "and the one that varies most, up to 139.2 ms."

Sets checked, with no gap found:
- F1's causal-claim set is the doc's Setup bullet, doc Finding 4 and the summary's first Findings bullet. All three now say load is unmeasured or likely, apart from item 1.
- F2's set is the doc Finding 3 and the summary's last Findings bullet. Both now say 16.7 ms. The grep finds no leftover "about 15 ms".
- F3's set is the doc Method section and the summary's Design decisions bullet. The two agree, and the grep finds no leftover "inside the traced commits".
- F4's set is the doc Finding 4 only, and it is fixed.

Not checked: the 349, 298 and 207 ms warm-up figures. The review already marked them unverified.

Throwaway repositories created: none.

Tool calls made:
1. `grep -rnE` over `docs` and `_lym/landing` for stale phrases. My context held the pre-change text but not a search of the whole change set for leftovers.
