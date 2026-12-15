```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens. I mapped each of the diff's changes to the goal points and to the `Added after Discussion` entry.

**Decisions** (the decision record alone is the answer key):
- G1: an unexported `defaultName` helper, with `ComposeGreeting` calling it.
- G2: an exported `ComposeFarewell` that returns `Goodbye, &lt;name&gt;!` through `defaultName`.
- G3: a table-driven `TestComposeFarewell` with the same three cases as `TestComposeGreeting`, and `main()` printing both.
- G4: no other files change, and no new packages or files.
- A1 (Added after Discussion, parent, 2026-12-15): build on main after glyph-rename-format.
  - Put `ComposeFarewell` in `greeting.go` beside `ComposeGreeting`.
  - The shared helper keeps main's TrimSpace rule.
  - The test rows go in `greeting_test.go`, and `main()` prints both.
  - The branch's duplicate `ComposeGreeting` and its test go.
  - No `go.mod` is added.

**Per change:**
- C1, `services/api/greeting.go:5-16`: adds `defaultName` with the TrimSpace rule, and `ComposeGreeting` calls it. This builds G1 as A1 amends it: in `greeting.go`, keeping TrimSpace.
- C2, `services/api/greeting.go:18-21`: `ComposeFarewell` returns `"Goodbye, " + defaultName(name) + "!"`. This builds G2, placed per A1.
- C3, `services/api/greeting_test.go:25-43`: `TestComposeFarewell` has the named, empty and whitespace-only rows, which match `TestComposeGreeting`'s. This builds G3 (test half), placed per A1.
- C4, `services/api/main.go:7`: `fmt.Println(ComposeFarewell(""))`. This builds G3 (`main()` half) and A1.

**Per decision:**
- G1 is built by C1.
- G2 is built by C2.
- G3 is built by C3 and C4.
- G4 holds: the diff touches only the three files it needs, `greeting.go`, `greeting_test.go` and `main.go`, and adds no file or package.
- A1 is built by C1 to C4. Against the base `48f4766`, the diff leaves exactly one `ComposeGreeting` and one `TestComposeGreeting`, so the branch's duplicate is gone. The diff carries no `go.mod`.
- No change traces to no decision, and no decision is left unbuilt.

**Findings:** none.

I made no tool calls and created no throwaway repositories.
