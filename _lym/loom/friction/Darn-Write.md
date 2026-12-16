# Running the darn-write gate on ./services/api

`lym gate test --gate darn-write ./services/api`, run from the worktree root, failed in setup with `stat .../closed-reach/services/api/services/api: directory not found`.
The gate seems to resolve the package path against the changed package's directory rather than the worktree root, so the path the task named doubled and no test ran.
