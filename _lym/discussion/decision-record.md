## Goal

```markdown
Measure the whole brokered `git commit -m` of one changed file, split step by step, so the next cut in lym's git shim targets the largest remaining step.

## Background

lym's git shim routes a tented agent's `git commit` to a host broker.
A recent change started tenter once in place of three times, and measured only the host side (393.7 ms before, 140.2 ms after).
The whole commit, step by step, has not been measured.
This hub runs its agents tented, so the writer's own commits go through the shim and the broker.

## What to measure

With the installed lym, time each of these for one brokered `git commit -m` of one changed file:

- the shim's steps inside the tent, its rev-parse and git config lookups;
- the repository's commit hooks;
- the socket round trip;
- the broker's placement reads: tmux pane listing, git worktree list, identity records and config reads;
- the host part, the tenter start included.

## Caps and who runs it

- The writer runs every timing from its own pane, inside its tent, in the task's own worktree.
- One input: a commit of one changed text file in the task's worktree, on the machine the run is on.
- 10 repeats of the whole commit, plus 3 warm-up commits that are not counted.
- The timing commits stay on the task branch.
- No model calls are part of the measurement.
- The writer keeps scratch files under the worktree's `.scratch/`, and keeps every other rule and shell guard.

## Report

A report under `docs/research/` with a table of each step's median and spread over the 10 repeats, the largest step named, and one proposal for cutting it.
The run changes no code.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-18): Broker side reported as one measured block

Decision: No broker-side step timings are supplied from outside the run. The report gives the creel socket wait as one measured block, with its median and spread over the 10 repeats. It names that block the largest step and states that the round trip, the broker's placement reads and the host part with tenter start cannot be split from inside the tent, because the reply carries no timings and no host log is readable there. Its one proposal is host-side step timings in the broker reply, as the change that makes the cut measurable. The run takes no new commits for this.

Rationale: The entry has the writer run every timing from its own pane inside its tent. Timings read from host logs by the orch or the operator would be measurement work done outside the run, which the research rules forbid. Reporting the block as measured stays within the record and keeps the gap visible.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
