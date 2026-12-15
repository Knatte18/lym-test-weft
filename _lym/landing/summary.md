# services/api: cover ComposeGreeting name edge cases

Adds `TestComposeGreetingNames` to `services/api/greeting_test.go`, a table-driven test beside the existing greeting tests.
It pins how `ComposeGreeting` treats a name that is not empty or whitespace-only: the name passes through verbatim.

- A name with surrounding spaces keeps them: `"  Ada  "` gives `"Hello,   Ada  !"`.
- A name with a non-ASCII letter is kept as is: `"Zoë"` gives `"Hello, Zoë!"`.
- A very long name, 1,100 bytes, is kept whole.

No production code changes.

## Design decisions

- The expected strings follow the documented contract of `ComposeGreeting`: "world" replaces only an empty or whitespace-only name, so every other name appears unchanged between `"Hello, "` and `"!"`.
- The long name is built with `strings.Repeat` and its expected greeting by concatenating the documented prefix and suffix around it, rather than writing out a 1,100-character literal.

## Merge danger

**Door:** two-way
**Blast radius:** tests
