```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff adding `IsEmptyName` and `TestIsEmptyName`.

**List: function or branch, case run, result**

`IsEmptyName` (`services/api/greeting.go:11-13`) is one expression with no branch. `strings.Trim` returns no error, so there is no failure path.

| Input | `strings.Trim(name, " ")` | Returns | Correct |
|---|---|---|---|
| `""` (zero value) | `""` | true | yes |
| `" "` (one space) | `""` | true | yes |
| `"   "` | `""` | true | yes |
| `" \t\n"` | `"\t\n"` | false | yes; the goal says "only spaces", and the doc comment at line 10 states this case |
| `"\u00a0"` (no-break space) | unchanged, since the cutset holds U+0020 only | false | yes, under the same literal reading |
| `"  Ada  "` | `"Ada"` | false | yes |
| `"A B"` (interior space) | `"A B"` | false | yes |
| `"\xff"` (invalid UTF-8) | unchanged | false | yes |

`TestIsEmptyName` (`services/api/greeting_test.go:51-70`):
- Each of the four rows expects the value traced above: correct.
- Failure branch: on a mismatch, `t.Errorf` prints the input, got and want in the order its format string names them: correct.
- The subtests run serially, so the closure over `test` reads the current row: correct.

`IsBlank`, `defaultName` and their callers are unchanged by the diff, and no state is written.

**Findings:** none.

**Tool calls:** none. These results are traced by reading; I ran no test myself.
