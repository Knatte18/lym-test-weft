# Report brokered git commit timings step by step

Adds `docs/research/gitshim-commit-timing.md`, a study of where the time goes in one `git commit -m` of one changed file through the git shim and its host broker.
It changes no code.

The study timed 10 counted commits after 3 warm-ups, run from inside the agent sandbox in this worktree.
Each commit ran under `strace`, and its timestamps cut the commit into contiguous segments that add up to the whole.
All 13 timing commits stay on the branch; each changes one line of `docs/research/gitshim-commit-timing-input.txt`.

## Findings

- The whole commit took a median of 173.3 ms (136.1–550.0 ms).
  The machine was under heavy load from other work, which accounts for most of the spread.
- The wait on the broker socket is the largest step: a median of 128.6 ms (104.4–391.5 ms), 74% of the whole.
  It holds the round trip, the broker's placement reads and the host part with the sandbox launcher's start.
  The broker's reply carries no timings and no host log is readable from inside the sandbox, so the report gives this as one measured block.
- The commit hooks cost only their lookup, a median of 2.4 ms: the repository has no commit hooks, and none runs.
- The shim process's own start is the largest step inside the sandbox, a median of 25.1 ms; the shim's git lookups together take about 15 ms.

## Proposal

Have the broker time its own steps and return them in its reply,
so the shim logs them beside its own spans and a re-run of the study names which host step to cut.

## Design decisions

- The broker side is reported as one measured block, not split by timings read from host logs:
  every timing comes from inside the sandbox, where the host steps cannot be observed.
- Tracing overhead lands on the in-sandbox segments only; one untraced warm-up commit (349 ms) sat inside the traced commits' spread.

## Merge danger

**Door:** two-way
**Blast radius:** docs
