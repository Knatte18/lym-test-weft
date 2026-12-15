```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to the decision that asks for it, and each decision to the changes that build it.

**Changes in the diff**
- None. `git rev-parse` gives `48f4766c39421cdb162c184b6a5b4440cc0ea4df` for both HEAD and the base, so `git diff 48f4766..HEAD` is empty, and `git status --short` printed nothing. No change exists that could trace to no decision.

**Per decision**
- Goal point 1, add a table-driven `TestShoutGreeting` beside the greeting tests with named, empty and whitespace-only cases: no change builds it. The "No change: TestShoutGreeting is already on main" entry supersedes it. The test is already on the base at `services/api/greeting_test.go:25-43`, with rows `"Ada"`→`"HELLO, ADA!"`, `""`→`"HELLO, WORLD!"` and `" \t\n"`→`"HELLO, WORLD!"`. Those strings match the doc comment at `services/api/greeting.go:13`. Not a finding.
- Goal point 2, change no production code and add no new files: met, because the diff is empty.
- Goal point 3, run the package tests with the gate: no change builds it. The "Finish without the gate run" entry drops it. Not a finding.
- Added entry "No change: TestShoutGreeting is already on main", no code and no commit on the task branch: met. The range holds no commit.
- Added entry "Finish without the gate run": its code side, no commit and no re-run, is met by the empty range. Its change-description side is outside this lens and is left to the handler.

**Findings**
- None.

**Tool calls**
- None. The inherited context already held the empty range, the clean status, the decision record and both greeting files.

**Throwaway repositories created**
- None.
