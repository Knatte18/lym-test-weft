## Goal

```markdown
The exported helper `FormatGreeting` in `services/api/main.go` has a name that under-describes what it does — it composes the whole greeting sentence, not merely formats one. Rename the existing exported function `FormatGreeting` to `ComposeGreeting`, updating its call site in `main()` and every reference in its existing table-driven test. This is a PURE RENAME task: no new behavior, no new symbols beyond the renamed one, no signature change. Preserve git history with surgical edits (identifier retargeting only).
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-15): Rename main's Greeting to ComposeGreeting

Decision: Option (b) of mail #204. Bring main into the branch and rename main's Greeting to ComposeGreeting in services/api: the function, its use in ShoutGreeting, the call in main() and the tests. The behaviour stays as on main, the TrimSpace rule included. ShoutGreeting keeps its name. FormatGreeting and the branch's own duplicate of the helper and its test go. Add no root go.mod: tier0 runs in services/api, where main has one.

Rationale: FormatGreeting is not on main; main's 47e693a and c0226c2 have Greeting and ShoutGreeting instead, so the rename the entry asks for applies to Greeting. ly:orch chose this in mail #246, and the pane message of 2026-12-15 sends the operator's questions to ly:orch.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
