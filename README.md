# Board

Rendered 2026-12-16 19:33 UTC; every age below is as of then.
Prime owner: `neve`.

## Settings

As read on `neve`.

| Beam | Autonomy | Triage cadence | Triage types | PR setting | Window | Max runs | Account | Tasks' account | Hub max runs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | **full** · [table](AUTONOMY.md) | _batch_ (default) | _bug_ (default) | **off** | _off_ (machine) | _3_ (default) | _auto_ (default) | _auto_ (default) | `8` |

| Hub setting | Value |
| --- | --- |
| Gate slots | `2` |
| Farm | _auto_ (default) |
| Intake | every `60` min, triage wait `24` h; automatic, since the root's autonomy is full |
| Default recipe | `darn` |
| Default profiles | arras `solid`, darn `light`, motif `solid`, raddle `light`, tapestry `solid` |
| Re-login | `A [1]` 14d left, until Dec 30 19:48 UTC; `B [2]` 11d 14h left, until Dec 28 09:40 UTC |

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## [P0 Root: entries under no project](project-root.md) (5)

Owner `neve`

### Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Document what a session in services/api can and cannot reach**<br>• Probe closed-means-closed and creel posts, report in the change description | [`glyph-closed-probe`](design-glyph-closed-probe.md) | darn | halted · Darn-Write | neve | `A [1]` | 1d<br>1d |  |
| T3 | **Add a Farewell helper to services/api with a test**<br>• Small darn task for the daily-use step: Farewell helper plus one test | [`lyt3-daily-farewell`](design-lyt3-daily-farewell.md) | darn | landing · Finalize | neve | `A [1]` | 12m<br>12m |  |

### Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Add an IsBlank helper to services/api (tenting on)**<br>• Timed task, tenting on | [`lyt3-cost-tent-on`](design-lyt3-cost-tent-on.md) | darn |  | 1 |  | 0m<br>0m |  |

### Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **Add and rename a greeting helper in services/api**<br>• Add a small greeting helper, call it from main, then rename it to a clearer name. | [`glyph-demo-greet`](design-glyph-demo-greet.md) | darn · speed |  |  | `B [2]` |  |  |
| T4 | `draft` **Add a ComposeGreeting helper with default-name handling in services/api**<br>• Extend the FormatGreeting helper in services/api with default-name handling and a unit test. | [`dummy-r2-greet`](design-dummy-r2-greet.md) | darn · speed |  |  |  | <br>3d |  |
