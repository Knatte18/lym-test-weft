# Measure the brokered git commit step by step

Adds a research report that times one whole brokered `git commit -m` of one changed file, split by step.
It changes no code.
The report is `docs/research/gitshim-commit-timing.md`, with its input file `docs/research/gitshim-commit-timing-input.txt`.

The git shim sends a sandboxed agent's `git commit` over a Unix socket to a host broker.
An earlier change cut the host side from 393.7 ms to 140.2 ms but never measured the whole commit.
This report supplies that measurement so the next cut targets the largest remaining step.

## Findings

- Over 10 counted commits after 3 warm-ups, the whole commit has a median of 173.3 ms (136.1 to 550.0 ms).
- The broker socket wait is the largest step, a median of 128.6 ms, 74% of the whole commit's median.
  It holds the socket round trip, the broker's placement reads and the host part with the launcher start.
  Those three cannot be split from inside the sandbox: the reply carries no timings and no host log is readable there.
- The commit hooks cost only their lookup, a median of 2.4 ms; no hook runs on a commit.
- Inside the sandbox, the shim's own process start is the largest step, a median of 25.1 ms.
- The proposal is to have the broker time its own steps and return them in its reply, so a rerun can name the host step to cut.

## Design decisions

- The broker side is reported as one measured block rather than estimated from host logs, which the run could not read.
- Steps are cut from `strace` timestamps of `execve`, `connect`, `read` and `exit_group` calls, so in-sandbox segments carry tracing overhead.
  The overhead was not measured.
- The timing commits (`Timing input: repeat 1` to `repeat 10`) stay on the branch, so the input file ends at repeat 10.

## To check by hand

- The machine was loaded during the run, with a load average of 12.1 to 15.1 on 12 cores for repeats 5 to 10 and no reading for repeats 1 to 4.
  The slowest commits, repeats 2 to 4, likely reflect it; confirm the medians on a quiet machine.
- The report's tracing-overhead statement rests on one untraced warm-up commit (349 ms against 298 ms and 207 ms traced).

## Merge danger

**Door:** two-way

**Blast radius:** low

The diff adds only a markdown report and a text input file under `docs/research/`; no code, build or test path reads either file.
