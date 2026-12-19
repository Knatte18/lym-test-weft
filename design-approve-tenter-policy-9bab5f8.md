# Approve the hub tenter policy of 6fa1680

`approve-tenter-policy-9bab5f8` · Note · user

The hub's tenter policy in `_bolt/_tenter/grants.yaml` changed again in commit `6fa1680` of the Bolt checkout, on top of `0822a00`.
Until this content is approved on this machine, tenter refuses the next launch or restart of a tented session in this hub.
Sessions already running keep the policy approved at their start.

## The step

From your own terminal, outside tenter:

```
TENTER_CONFIG_DIR=/home/knatte/Code/lym-test-LYMHUB/_bolt/_tenter lym tenter approve
```

## What the change does

`6fa1680` sets `network.local_tcp` from `deny` to `allow` in the agent tent, so a test host can bind a local port.
This widens what a session reaches: a tented session can now open and reach TCP ports on the loopback,
which includes any local service listening there.

If `0822a00` was never approved here, the same approval also takes in its changes:

- Drops the session's own `TMPDIR` grant; each start gets a private, empty `/tmp` and a private home instead.
- Adds a read-only grant on the host's NuGet package cache, `~/.nuget/packages`.
- Names in its header the `lym sandbox` route through the hub's own creel socket,
  and the connect the private `/tmp` gives on every socket under lym's temp root.

## Drift from lym's shipped policy

lym now reports that the hub policy differs from lym's shipped agent policy, `internal/tenting/agentpolicy/grants.yaml` as of loomyard `7817994d6`, at:
`env.set.GOCACHE`, `env.set.GOMODCACHE`, `grants.agent-cache`, `grants.agent-go-build-cache`, `grants.agent-go-module-cache`,
`grants.cargo-bin`, `grants.etc.except`, `grants.fnm-node`, `grants.git-user-config`, `grants.gitconfig`, `grants.rustup`,
`grants.uv-python`, `network.proxy.untrusted.budgets.session_bytes`, `placeholders.agent_cache`, `private.home.size`,
`private.tmp.size` and `required`.

The shipped policy raises `session_bytes` from 16384 to 1048576, which ends the repeated budget notices (loomyard issue 510).
Taking the shipped policy in, as `0822a00` did for `ef2ddaa2b`, and then approving once covers both steps.
Keep `local_tcp: allow`; the shipped policy sets it too.

Close this note done once the approval passes.
