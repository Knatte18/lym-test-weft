```yaml
lens: code-affected-set
outcome: reported
```

code-affected-set lens: I checked everything outside the diff's own lines that reads, calls or describes what the diff adds.

Per change, what reads it and whether it is covered:
- New exported function `Farewell(name string) string` (`services/api/greeting.go:23-26`):
  - Callers: nothing in the repository calls it apart from its own test. Covered, and nothing is left stale.
  - Tests: only `TestFarewellAddressesName` (`services/api/greeting_test.go:69-73`) asserts it. Covered.
  - `main.go`: it prints `ComposeGreeting`, `ComposeFarewell` and `ComposeWelcome` (`services/api/main.go:6-8`). No rule asks it to print `Farewell`, and the record says to leave `main` as it is. Covered.
  - Docs: `services/api/doc.go` holds only the package line, and `README.md` lists no functions. Neither is made stale.
  - Notes and fixtures: `services/api/reach.txt` and `services/api/s2-note.txt` don't mention the greeting functions. Not affected.
  - Repository rule documents: the only one is `CLAUDE.local.md`, the same text as `AGENTS.override.md`. It holds working-method rules and nothing about code. There is no `PATTERN.md` and no `pattern/` directory, so the "Declared PATTERN changes landed" check doesn't apply. Covered.
  - Stencils: the diff touches none, so "Stencil wording" doesn't apply.
- `ComposeFarewell` and `defaultName`: their behaviour is unchanged, and `Farewell` only calls `ComposeFarewell`. The test that asserts `ComposeFarewell`, `TestComposeFarewell` (`services/api/greeting_test.go:49-67`), and the `main.go:7` caller still hold. Covered.
- Commit message of 62ebc5f, "services/api: add Farewell returning ComposeFarewell's farewell": it has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. None is needed, because the diff departs from no pattern, loosens no check and fixes no bug. Covered.

Findings: none.

Tool calls:
1. `find` for `CLAUDE*.md`, a read of `services/api/reach.txt` and `services/api/s2-note.txt`, and a repository-wide grep for farewell. My context lacked the full list of repository rule files, the contents of those two notes, and any non-Go mention of farewell.

I created no throwaway repository.
