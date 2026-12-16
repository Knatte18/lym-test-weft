```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens, checking what the diff forces outside the lines it touches.

**Affected set per change**

1. New function `IsEmptyName` (`services/api/greeting.go:10-13`)
   - Callers: none outside its test. Nothing needs to call it, since the goal asks only for a helper. Covered.
   - Name collisions in package `main`: none; the searched tree holds one definition. Covered.
   - Imports: `strings` was already imported at `greeting.go:3`. Covered.
   - Existing functions: `IsBlank`, `defaultName` and the composers are unchanged, so the output of `main.go:6-8` and their tests still hold. Covered.
   - Docs: `README.md` and `doc.go:1` describe no individual helper, so neither goes stale. `reach.txt` and `s2-note.txt` do not mention the helpers. Covered.
2. New test `TestIsEmptyName` (`services/api/greeting_test.go:51-70`)
   - It reads only `IsEmptyName`, shares no fixture or state, and no other test asserts on it. Covered.
3. Repository rules
   - There is no `PATTERN.md`, `pattern/`, `CONSTRAINTS.md` or tracked `CLAUDE.md`. The untracked `CLAUDE.local.md` states working rules for the agent, none of which describes this code. No PATTERN changes are declared. Covered.
   - The diff changes no stencil. Not applicable.
4. Commit message of `0f289e2`
   - "services/api: add an IsEmptyName helper" matches the diff. It carries no `Pattern-Departure:` trailer, and nothing in the diff needs one. Covered.

**Findings**

None.

**Tool calls**

None made; the inherited context held the whole tracked tree.
