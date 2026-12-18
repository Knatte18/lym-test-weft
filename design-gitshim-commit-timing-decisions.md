# Decide the next cut in the brokered git commit

`gitshim-commit-timing-decisions` · Note · feature

Depends on: [`gitshim-commit-timing`](design-gitshim-commit-timing.md)

The brokered-commit timing study is at `docs/research/gitshim-commit-timing.md`.
Over 10 commits of one changed file, the whole `git commit -m` took a median of 173 ms (136–550 ms under heavy machine load).

Findings that ask for a decision:

1. The wait on the broker socket is the largest step: a median of 129 ms, 74% of the commit.
   It holds the round trip, the broker's placement reads and the host part with the tenter start,
   which cannot be split from inside the tent: the broker reply carries no timings and no host log is readable there.
   Decide whether to add host-side step timings to the broker reply (socket receive, each placement read, tenter start, host commit),
   written to the shim's trace log, and then re-run the study to pick the host step to cut.
2. lym's own process start is the largest in-tent step: a median of 25 ms, up to 139 ms under load.
   Decide whether it is worth a cut after the broker side.
