---
title: Troubleshooting
description: Diagnose common Goauld deployment and connection problems
weight: 6
---

Start with [Diagnose an agent]({{< ref "06-troubleshooting/01-diagnose" >}}), then use the relevant component guide:

- [The agent does not appear]({{< ref "06-troubleshooting/02-agent-missing" >}})
- [Control works, but SSH fails]({{< ref "06-troubleshooting/03-ssh-fails" >}})
- [The agent repeatedly reconnects]({{< ref "06-troubleshooting/04-reconnects" >}})

- [Server healthchecks]({{< ref "03-server/04-healthcheck" >}})
- [Connection flow]({{< ref "02-agent/07-connection_flow" >}})
- [Access control]({{< ref "03-server/03-access_control" >}})
- [Client authentication]({{< ref "04-client/01-authentication" >}})
- [Transport configuration]({{< ref "02-agent/01-tunnels" >}})
- [Persistent sessions]({{< ref "04-client/24-sessions" >}})

When reporting a problem, include the Goauld version, operating system, selected transport, the exact command, and the relevant server and agent log lines. Remove tokens, private keys, hostnames, and addresses before sharing logs.
