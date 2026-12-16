```yaml
lens: code-affected-set
outcome: reported
```

code-affected-set lens: what the `IsBlank` addition and the `defaultName` refactor force outside the lines the diff touches.

**Per change, the affected set**

- **New exported `IsBlank(name string) bool`** (`services/api/greeting.go:5-8`)
  - Callers: `defaultName` (`greeting.go:12`) and `TestIsBlank` (`greeting_test.go:44`). Nothing else in the repository calls it. Covered.
  - Docs: `services/api/doc.go` is a one-line package comment that lists no functions, and `README.md` describes no API, so neither needs an edit. Covered.
  - Repository rules: there is no `PATTERN.md`, no `pattern/` directory and no repository `CLAUDE.md` outside the lym files. `AGENTS.override.md` holds only workflow rules. Nothing here constrains the change.
- **`defaultName` now calls `IsBlank`** (`greeting.go:12`; the logic is the same `strings.TrimSpace(name) == ""`)
  - Callers: `ComposeGreeting:20`, `ComposeFarewell:25` and `ComposeWelcome:35`, plus `Farewell` and `ShoutGreeting` one hop further. `main.go` calls `ComposeGreeting`, `ComposeFarewell` and `ComposeWelcome` with `""`.
  - Behaviour is the same for every input, so no caller needs a change.
  - The whitespace rows (`" \t\n"`) in `TestComposeGreeting`, `TestComposeFarewell`, `TestComposeWelcome` and `TestShoutGreeting` (`greeting_test.go:59,79,105,125`) still hold.
  - The doc comments on `defaultName` and the Compose functions (`greeting.go:10,18,23,28,33,38`) say "empty or whitespace", which still matches. Covered.
- **New test `TestIsBlank`** (`greeting_test.go:29-49`)
  - No fixture or other test reads it.
  - Its doc wording matches the summary (`_lym/landing/summary.md:9`). Covered.
- **Commit message and departures**
  - Commit af7b8a1 states the `defaultName` refactor ("defaultName now uses it").
  - No `Pattern-Departure:` trailer is needed, because there is no PATTERN entry to depart from. Covered.
- **Non-Go files in `services/api`**
  - `reach.txt`, `s2-note.txt` and `main.go` don't mention blank-name handling. Not affected.

**Findings**

None. Every member of the affected set either stays correct or is updated in the diff.

Tool calls:
1. One Bash call: checked whether `PATTERN.md`, `pattern/` or a repository `CLAUDE.md` exists; read `main.go`, `reach.txt` and `s2-note.txt`; grepped the repository for blank/whitespace/`TrimSpace` outside the greeting files. The manifest had not listed those files or checked for the rule documents.

I created no throwaway repository.
