---
round: 1
focus:
  - "docs/research/gitshim-commit-timing.md: does the table give a median and spread over exactly 10 counted repeats, with 3 uncounted warm-ups, for each step the record lists (shim rev-parse and config lookups, hooks, socket wait)?"
  - "Does the report follow the Decisions entry: broker side as one measured socket-wait block, named the largest step, with the statement that round trip, placement reads and host part cannot be split from inside the tent, and one proposal (host-side step timings in the broker reply)?"
  - "Are the quoted figures consistent between the table, the prose and the largest-step claim, and does each rest on a measurement actually taken on the changed path, not on the earlier 393.7/140.2 ms host-side numbers?"
  - "Scope: the run changes no code. Does the diff touch only docs/research files, and are the timing commits and the input file consistent with the one-changed-text-file input?"
  - "Does the report claim anything about broker internals or tenter start that was not measured from inside the tent?"
---

Seed focus for round 1 of a docs-only research diff.
