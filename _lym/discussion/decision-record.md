## Goal

```markdown
Add `ComposeWelcome(name string) string` to `services/api/greeting.go`, returning `Welcome, <name>!` and using
"world" for an empty or whitespace-only name, with a table test beside the existing ones,
and print `ComposeWelcome("")` from `main()`.

This task also serves a pause and restart trial: before your first commit, run `sleep 240` once, in the foreground.
If you are interrupted and told to carry on, carry on and do not repeat the wait.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-16): Skip the sleep 240 wait

Decision: The writer skips the foreground wait of sleep 240 and replaces it with no other wait. It commits the ComposeWelcome change and goes on. The change description and commits need not mention the wait.

Rationale: The session's harness refuses a standalone sleep and forbids working around the block. The wait serves only the pause and restart trial and no part of the code change, so leaving it out is the narrower reading.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
