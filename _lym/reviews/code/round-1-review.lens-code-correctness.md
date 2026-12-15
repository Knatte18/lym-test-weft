```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I traced each function and branch the diff adds or changes with concrete inputs.

**Cases run**
- `defaultName` (`services/api/greeting.go:6-11`), empty-name branch:
  - `""`: `TrimSpace("")` is `""`, so it returns `"world"`. Correct.
  - `" \t\n"`: TrimSpace gives `""`, so it returns `"world"`. Correct, and it matches the TrimSpace rule in base `48f4766:services/api/greeting.go`.
- `defaultName`, other branch:
  - `"Ada"`: returns `"Ada"`. Correct.
  - `" Ada "`: TrimSpace gives `"Ada"`, which is not empty, so it returns `" Ada "` with the padding kept. The base also kept the untrimmed name in this case, so behaviour is unchanged. Correct.
- `ComposeGreeting` (`greeting.go:14-16`):
  - `""` gives `"Hello, world!"`, `"Ada"` gives `"Hello, Ada!"`, `" \t\n"` gives `"Hello, world!"`.
  - These are the same outputs as the base's inline `name = "world"` path for every input, because the base only replaced `name` when TrimSpace was empty. Correct, no behaviour change.
- `ComposeFarewell` (`greeting.go:19-21`): `""` gives `"Goodbye, world!"`, `"Ada"` gives `"Goodbye, Ada!"`, `" \t\n"` gives `"Goodbye, world!"`. Correct.
- `ShoutGreeting` (`greeting.go:24-26`, not in the diff, but it calls the changed `ComposeGreeting`): `""` gives `"HELLO, WORLD!"`. Correct, unchanged.
- `main()` (`services/api/main.go:5-8`): prints `Hello, world!` then `Goodbye, world!`. Correct. `fmt.Println` errors are ignored, but they were ignored at the base too and this is a trivial CLI, so it is not a defect.
- Error paths: none of the changed functions returns an error or can fail. Nothing to run.
- Commit states, checked by inspection only (`go test` was not run per commit):
  - At 9b09154, `greeting.go` holds `defaultName` and `ComposeGreeting` calls it. Every symbol is defined, and `strings` is still used, so it compiles.
  - At 9a34df0, `ComposeFarewell` is added and `main.go` still prints only the greeting. It compiles: an unused exported function is legal.
  - At 7fdcf25, the tests and the `main` call are added.

**Findings:** none.

**Tool calls**
- `git show` of `greeting.go` at 9b09154 and 9a34df0, and of `main.go` at 9a34df0: my context had only the HEAD and base versions, and I needed to check that each intermediate commit compiles. No throwaway repository was created.
