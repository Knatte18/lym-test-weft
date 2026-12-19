# P0 Root: entries under no project

Rendered 2026-12-19 16:39 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _off_ (machine) · Max runs _3_ (default) · Account _auto_ (default) · Tasks' account _auto_ (default)

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Document what a session in services/api can and cannot reach**<br>• Probe closed-means-closed and creel posts, report in the change description | [`glyph-closed-probe`](design-glyph-closed-probe.md) | darn | halted · Darn-Write | neve | `A [1]` | 4d<br>4d |  |

## Draft (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | `draft` **Add and rename a greeting helper in services/api**<br>• Add a small greeting helper, call it from main, then rename it to a clearer name. | [`glyph-demo-greet`](design-glyph-demo-greet.md) | darn · speed |  |  | `B [2]` |  |  |
| T4 | `draft` **Add a ComposeGreeting helper with default-name handling in services/api**<br>• Extend the FormatGreeting helper in services/api with default-name handling and a unit test. | [`dummy-r2-greet`](design-dummy-r2-greet.md) | darn · speed |  |  |  | <br>6d |  |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U1 |  | **Approve the hub tenter policy of 6fa1680**<br>• Take in lym shipped agent policy of 7817994d6, then run lym tenter approve from your own terminal | [`approve-tenter-policy-9bab5f8`](design-approve-tenter-policy-9bab5f8.md) |  | 20h<br>18m |  |

## Features (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| F1 |  | **Decide the next cut in the brokered git commit** | [`gitshim-commit-timing-decisions`](design-gitshim-commit-timing-decisions.md) |  | 1d<br>1d |  |
