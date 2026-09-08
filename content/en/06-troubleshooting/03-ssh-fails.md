---
title: Control works, but SSH fails
description: Troubleshoot SSH sessions after an agent has registered
weight: 3
---

If the agent is visible in `tealc list` but `tealc ssh AGENT_NAME` fails, the control path is working and the problem is probably in the data path.

Check:

- the agent's SSH service is enabled;
- the server SSH listener or `ssh-websocket` endpoint is enabled;
- the client is using the intended `--ssh-server` or `--ws` mode;
- the agent's SSH port matches the server configuration; and
- the operator IP is allowed by `allowed-ips`.

Run the client with verbose logging:

```bash
tealc --verbose ssh AGENT_NAME
```

Expected output when the SSH data path is healthy:

```text
TODO_PLACEHOLDER_HERE
```

For an HTTP-only path, confirm that the server has `ssh-websocket: true` and use:

```bash
tealc --ws ssh AGENT_NAME
```

If SSH opens but a particular feature fails, test that feature separately: [file transfers]({{< ref "04-client/05-scp" >}}), [forwards]({{< ref "04-client/20-forward" >}}), or [proxies]({{< ref "04-client/04-proxies" >}}).
