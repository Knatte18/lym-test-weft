# Approve the hub tenter policy of 9bab5f8

`approve-tenter-policy-9bab5f8` · Note · user

The hub's tenter policy in `_bolt/_tenter/grants.yaml` now stands at commit `9bab5f8` of the Bolt checkout,
which takes in lym's shipped agent policy with the per-hub agent cache.
Until this content is approved on this machine, tenter refuses the next launch or restart of a tented session in this hub.
Sessions already running keep the policy approved at their start.

## The step

From your own terminal, outside tenter:

```
TENTER_CONFIG_DIR=/home/knatte/Code/lym-test-LYMHUB/_bolt/_tenter lym tenter approve
```

## What the approval takes in

The changes since the last approved content, which may reach back to `0822a00`:

- `0822a00`: a private, empty `/tmp` and home per start in place of the `TMPDIR` grant;
  a read-only grant on `~/.nuget/packages`; the `lym sandbox` route through the hub's creel socket.
- `6fa1680`: `network.local_tcp: allow`, so a tented session can bind and reach ports on the loopback,
  any local service listening there included.
- `9bab5f8`: lym's shipped policy with a per-hub agent cache for Go builds and modules,
  grants for the toolchains it ships (such as uv's Python, fnm's Node and rustup),
  and `session_bytes` raised from 16384 to 1048576, which ends the repeated budget notices (loomyard issue 510).

Close this note done once the approval passes.
