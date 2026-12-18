```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff adds with concrete inputs.

**What I ran:**
- `Praise` (`services/api/greeting.go:44-46`) has one branch, no error path and calls nothing that can fail. It only concatenates strings.
  - `"Ada"` gives `"Great job, Ada!"`. Correct, and it matches the goal's `Great job, <name>!`.
  - `""` gives `"Great job, !"`. Correct as specified: the goal substitutes `<name>` literally, and the doc comment says the name is "used as given" (`greeting.go:43`). This is not a correctness defect. Whether it should fall back to a default name like the other functions in the file is a question of matching the spec and the neighbouring functions, which is the handler's call.
  - `" \t\n"` gives `"Great job,  \t\n!"`. Correct as given, for the same reason.
  - Non-ASCII `"Zoë"` gives `"Great job, Zoë!"`. Correct, since Go keeps UTF-8 bytes intact when joining strings.
- `TestPraiseAddressesName` (`services/api/greeting_test.go:138-142`) has one assertion. It compares `Praise("Ada")` exactly to the literal `"Great job, Ada!"`, which is independent of the code under test. On failure it reports the input, the result and the expected value correctly. Correct.

**Findings:** none.

**Tool calls:** none.

**Throwaway repositories created:** none.
