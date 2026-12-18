```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the decision record, which is the only answer key.

**Decisions** (decision record alone: the goal points under `## Goal`; the record has no `Added after Discussion` entries)
- G1: add `Praise(name string) string` to `services/api/greeting.go`, returning `Great job, <name>!`. It is built by C1.
- G2: add a test for it in `services/api/greeting_test.go`. It is built by C2.

**Changes**
- C1: `services/api/greeting.go:43-46` (diff lines 9-12) adds `Praise` with its doc comment. It traces to G1.
- C2: `services/api/greeting_test.go:138-142` (diff lines 25-29) adds `TestPraiseAddressesName`. It traces to G2.

**Findings:** none. Every hunk traces to a goal point, every goal point has a change that builds it, and the commit `c5ea921` touches no other file (from `git diff --stat` over the range).

Tool calls: none. Every file I needed was already in my context. I created no throwaway repositories.
