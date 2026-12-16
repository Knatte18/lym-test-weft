# P0 Root: entries under no project

Rendered 2026-12-16 09:41 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _off_ (machine) · Max runs _3_ (default) · Account _auto_ (default) · Tasks' account _auto_ (default)

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Document what a session in services/api can and cannot reach**<br>• Probe closed-means-closed and creel posts, report in the change description | [`glyph-closed-probe`](design-glyph-closed-probe.md) | darn | halted · Darn-Write | neve | `A [1]` | 18h<br>18h |  |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Probe what a session in services/api can reach** | [`closed-reach`](design-closed-reach.md) | darn · speed |  | 1 |  | 0m<br>0m |  |

## Draft (5)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **Add and rename a greeting helper in services/api**<br>• Add a small greeting helper, call it from main, then rename it to a clearer name. | [`glyph-demo-greet`](design-glyph-demo-greet.md) | darn · speed |  |  | `B [2]` |  |  |
| T4 | `draft` **Add a ComposeGreeting helper with default-name handling in services/api**<br>• Extend the FormatGreeting helper in services/api with default-name handling and a unit test. | [`dummy-r2-greet`](design-dummy-r2-greet.md) | darn · speed |  |  |  | <br>2d |  |
| T5 | `draft` **Add a ComposeWelcome helper** | [`daily-greet`](design-daily-greet.md) | darn · speed |  |  |  | 0m<br>0m |  |
| T6 | `draft` **Add a ComposeThanks helper** | [`cost-thanks`](design-cost-thanks.md) | darn · speed |  |  |  | 0m<br>0m |  |
| T7 | `draft` **Add a ComposeApology helper** | [`cost-sorry`](design-cost-sorry.md) | darn · speed |  |  |  | 0m<br>0m |  |
