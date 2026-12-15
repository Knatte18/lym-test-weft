# services/api: no change, ShoutGreeting already has its table-driven test

The requested table-driven `TestShoutGreeting` in `services/api/greeting_test.go` already exists on the base branch.
Commit `c0226c2` added it beside `TestComposeGreeting`, and `48f4766` kept it.
Its rows cover the three requested cases with the strings the helper's doc comment implies:

- a normal name: `"Ada"` gives `"HELLO, ADA!"`;
- an empty name gives `"HELLO, WORLD!"`;
- a whitespace-only name, `" \t\n"`, gives `"HELLO, WORLD!"`.

This branch therefore holds no commit and changes no file.

## Design decisions

- No extra coverage is added: the existing test covers every requested case.
- The package tests were not run.
  The one test run requested was refused by the sandbox before any test ran:
  its grants cover the account's credentials file "with write, so the program could rewrite it".
  Changing those grants falls outside this change, and with no code changed there is nothing new for the tests to check.

## Merge danger

**Door:** two-way
**Blast radius:** none
