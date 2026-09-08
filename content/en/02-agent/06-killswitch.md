---
title: Killswitch
description: Goauld agent killswitch
weight: 6
---

The killswitch stops an agent after a configured number of running days. Use it as a safety boundary for time-limited operations, not as the only retirement mechanism.

## Quick configuration

```yaml
kill-switch: 7
```

The equivalent option is `--kill-switch DAYS`. The default is seven days; `0` disables the killswitch.

## Behavior

The timer starts when the agent process starts. When the configured duration expires, the process shuts down and its active SSH channels and in-memory persistent sessions end.

A process restart starts a new timer and can therefore extend the effective lifetime beyond the configured number of days.

## Operational limitations

- The killswitch is based on process runtime, not a fixed expiration date.
- It does not remove the agent binary or its server-side record.
- Confirm retirement with `tealc list`, then remove the binary and server record separately when required.
