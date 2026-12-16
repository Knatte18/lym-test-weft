```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point, and each goal point to the changes that build it.

**Goal points** (from the decision record's `## Goal`. The record has no `Added after Discussion` entries.)
- G1: add `IsBlank(name string) bool` in `services/api/greeting.go`, returning true when name is empty or only spaces.
- G2: add one test in `greeting_test.go`.
- G3: run the tests with the lym gate before finishing.

**Changes in the diff**
- C1, new `IsBlank` (`services/api/greeting.go:5-8`): traces to G1. Its semantics are broader than the goal's wording (see F2).
- C2, `defaultName` now calls `IsBlank` (`services/api/greeting.go:12`): traces to no goal point. G1 asks only to add a helper and does not force this edit, because `defaultName` was neither stale nor broken. No `Pattern-Departure:` trailer covers it (commit af7b8a1). See F1.
- C3, `TestIsBlank` (`services/api/greeting_test.go:29-49`): traces to G2. It is one table-driven test, as asked.

**Goal points and what builds them**
- G1: built by C1.
- G2: built by C3.
- G3: no change in the diff builds it, and none could, because it is a process step. The summary says the writer did not run the suite (`_lym/landing/summary.md:15-16`). Under the rubric, the verify gate that ran on this tree owns the test result, so I raise no finding.

**Findings**

F1
- Severity: LOW
- Class: scope
- Location: `services/api/greeting.go:12`
- Summary: the `defaultName` refactor to call `IsBlank` is unrequested scope that no goal point asks for and no traced change forces. It keeps behaviour, because `IsBlank` holds the same `strings.TrimSpace(name) == ""` expression it replaces. The commit message names the change, but no `Pattern-Departure:` trailer justifies it.
- Evidence: the diff hunk at `greeting.go:16-17`, the goal at `decision-record.md:4`, and the commit af7b8a1 message.

F2
- Severity: LOW
- Class: scope
- Location: `services/api/greeting.go:6-7`
- Summary: `IsBlank` returns true for any whitespace, including tabs and newlines. The goal says "empty or only spaces". The broader reading is a departure from the goal's literal wording, and the commit states it only as "whitespace only" with no departure trailer. The summary justifies it by consistency with `defaultName` (`summary.md:13-14`), and the `TestIsBlank` row "mixed whitespace only" pins it (`greeting_test.go:37`).
- Evidence: `decision-record.md:4` and `greeting.go:5-7`.

I made no tool calls and created no throwaway repositories.
