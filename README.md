# Board

Rendered 2026-12-15 11:09 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | _off_ (default) · [table](AUTONOMY.md) | _batch_ (default) | _bug_ (default) | **off** | _off_ (machine) | _3_ (default) | _auto_ (default) | _auto_ (default) | `8` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | _off_ (default) |
| Intake | every `60` min, triage wait `24` h; on the operator's word |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 15d 8h left, until Dec 30 19:48 UTC; `B [2]` 12d 22h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P0 Root: entries under no project](project-root.md) (4)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Add and rename a greeting helper in services/api**<br>• Add a small greeting helper, call it from main, then rename it to a clearer name. | [`glyph-demo-greet`](design-glyph-demo-greet.md) | darn · speed | Darn-Write | neve | `B [2]` |  |  |
| T2 | **Rename FormatGreeting to ComposeGreeting in services/api**<br>• Pure rename of an existing exported helper to a clearer name | [`glyph-rename-format`](design-glyph-rename-format.md) | darn · speed | Darn-Write | neve | `B [2]` |  |  |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Add a farewell path alongside ComposeGreeting in services/api**<br>• Extract a defaultName helper, add ComposeFarewell, and cover it with a table-driven test. | [`r4-crash-hub`](design-r4-crash-hub.md) | darn |  | 1 |  |  |  |

### Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | `draft` **Add a ComposeGreeting helper with default-name handling in services/api**<br>• Extend the FormatGreeting helper in services/api with default-name handling and a unit test. | [`dummy-r2-greet`](design-dummy-r2-greet.md) | darn · speed |  |  |  | <br>1d |  |
