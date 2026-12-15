## Goal

```markdown
In services/api, ShoutGreeting has no test of its own. Add a table-driven test TestShoutGreeting beside the existing greeting tests, covering a normal name, an empty name and a whitespace-only name, with the expected strings taken from the helper's documented behaviour. Change no production code and add no new files unless the existing test file does not fit. Run the package tests with the hub's gate before finishing.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-15): No change: TestShoutGreeting is already on main

Decision: The task lands no code and makes no commit on the task branch. TestShoutGreeting on main covers the named, empty and whitespace-only cases the entry asks for. No extra coverage is added. Run the package tests with the hub's gate once, as the entry asks, and then finish.

Rationale: c0226c2 added the table-driven test, and 48f4766 kept it. The orch read it in services/api/greeting_test.go on main and found all three cases with the documented strings.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
