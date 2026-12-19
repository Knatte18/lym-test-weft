# Approve the hub tenter policy of 0822a00

`approve-tenter-policy-6fa1680` · Note · user

The hub's tenter policy in `_bolt/_tenter/grants.yaml` changed in commit `0822a00` of the Bolt checkout, which takes in lym's shipped agent policy of `ef2ddaa2b`.
Until this content is approved on this machine, tenter refuses the next launch or restart of a tented session in this hub.
Sessions already running keep the policy approved at their start.

## The step

From your own terminal, outside tenter:

```
TENTER_CONFIG_DIR=/home/knatte/Code/lym-test-LYMHUB/_bolt/_tenter lym tenter approve
```

## What the change does

- Drops the session's own `TMPDIR` grant; each start gets a private, empty `/tmp` and a private home instead,
  holding only what the grants name beneath them.
  The host's `/tmp` and home are no longer visible in the session beyond those grants.
- Adds a read-only grant on the host's NuGet package cache, `~/.nuget/packages`.
- Names in its header the `lym sandbox` route through the hub's own creel socket,
  and the connect the private `/tmp` gives on every socket under lym's temp root.

The NuGet read grant and the sandbox route widen what a session reaches;
the private `/tmp` and home narrow it.

Close this note done once the approval passes.
