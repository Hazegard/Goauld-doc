---
title: The agent repeatedly reconnects
description: Investigate unstable agent transports
weight: 4
---

Repeated reconnects usually indicate an unstable egress path, an expired working window, a proxy interruption, or an agent process restart.

Example healthy connection log:

```text
TODO_PLACEHOLDER_HERE
```

Example reconnect/failure log:

```text
TODO_PLACEHOLDER_HERE
```

Compare the agent and server logs and check:

- heartbeat RTT and timeout messages;
- reconnect count and transport failures in [metrics]({{< ref "03-server/07-metrics" >}});
- agent process restarts;
- proxy authentication or idle timeout messages;
- TLS certificate validity and clock skew; and
- [working-days]({{< ref "02-agent/08-working_days" >}}) and killswitch settings.

Try one transport at a time when isolating the problem. Start with the simplest path available, then test the configured fallback transports. Record which transport remains stable before changing the deployment permanently.
