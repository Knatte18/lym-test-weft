## Goal

```markdown
In services/api add a Farewell(name string) string helper in greeting.go returning a farewell with the name, with one test in greeting_test.go. Run the tests with the lym gate before you finish.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-16): Farewell delegates to ComposeFarewell

Decision: Add Farewell(name string) string to services/api/greeting.go as the entry asks, with a body that only returns ComposeFarewell(name), and one test in greeting_test.go that pins Farewell for a given name. Leave ComposeFarewell, its test and main as they are. The verify gate on the committed tree is the test run the entry asks for, so the writer runs no gate of its own.

Rationale: The entry names the function and its test outright, and ComposeFarewell from 03ab172 already holds the logic. Delegating delivers what was asked without a second copy of that logic, and dropping the task would change its scope.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
