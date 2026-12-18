---
round: 1
ledger:
  - key: load-readings-unrecorded-causal-claim
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: git-lookup-total-mismatch
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: tracing-overhead-conclusion-overreach
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: socket-wait-absolute-growth-repeat-3
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised four low-weight findings (F1 to F4) against the timing report. None is gating. Each has a local wording fix that the finding text already states.
