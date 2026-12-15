## Goal

```markdown
In services/api/main.go, add a new exported helper function in that same package that builds and returns a short greeting string (e.g. given a name, returns a greeting message). Update main() to call this new helper so it is actually used (printing the result is fine). Once that is in place, rename the helper to a more descriptive name that better reflects what it does. Keep the change minimal and scoped to services/api -- no new files or packages needed beyond what main.go already has, unless a bundled test file is appropriate for the new helper.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-15): Drop the change: main already has the helper

Decision: Option (a) of mail #199. The task adds no helper and renames none. The branch ends with no net change against main: FormatGreeting, its test, its call in main() and the root go.mod from 56c0545 all go, and services/api reads as it does on main. Get there with new commits, never by rewriting history.

Rationale: Main's 47e693a already has Greeting(name) and calls it from main(), so the entry's helper exists. The call came in the orch's pane on 2026-12-15 from ly:orch, stating that it stands in for the operator: take the narrower option on #199.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
