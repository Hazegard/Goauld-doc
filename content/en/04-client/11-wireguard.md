---
title: WireGuard
description: Goauld client WireGuard TUN interface
weight: 11
---

The client can create a WireGuard TUN interface for TCP, UDP, and ICMP traffic through an agent without relying on a SOCKS proxy. The agent must have WireGuard enabled; see [Agent WireGuard]({{< ref "02-agent/04-wireguard" >}}).

## Prerequisites

- Enable `wg-enabled` on the agent.
- Install `wg-quick` on Linux or macOS, or WireGuard on Windows.
- Confirm that the client can connect to the agent.

## Quick usage

Generate a client key pair:

```bash
tealc wireguard generate
```

Add the printed `wg-public-key`, `wg-private-key`, and `wg-ip` values to the client configuration, then start the interface:

```bash
tealc wireguard start AGENT_NAME
```

Verify the interface with the operating system's network tools, then test a known address reachable from the agent. `tealc wireguard start` remains in the foreground while the interface is active. Press Ctrl-C to stop the command; `tealc` then tears down the WireGuard interface automatically.

> [!NOTE]
>
> The `--loopback` flag uses the special address range `240.0.0.0/8`, which is translated into `127.0.0.0/8` on the agent. This enables WireGuard clients to access the agent's loopback network (localhost services).

## Generated configuration

`tealc wireguard generate` prints values like these for you to add to `tealc.yaml`:

```yaml
wireguard:
  start:
    wg-public-key: yIBaM2WHj9gDcxRxIFtvKrxj6jrosjYsaP34i7BkJ2A=
    wg-private-key: dPu5bpPpZLDi4t40iHDz+KCkIh0za32Jz+uxNdVth0Q=
    wg-ip: 100.125.104.221
```

The displayed keys are examples only. Generate a new key pair for each operator workstation and do not commit the private key. These values are persistent client settings stored in `tealc.yaml`.

> [!NOTE]
>
> On Linux and macOS, `tealc` runs `wg-quick` through `sudo`. Ensure `sudo` can run the command without an interactive password prompt. No elevation is used on Windows.

## Runtime interface file

When the interface starts, `tealc` creates a separate WireGuard runtime configuration at:

```text
[OS user cache directory]/tealc/[transformed-agent-id].conf
```

This runtime file is not `tealc.yaml`: it contains the generated interface configuration used by `wg-quick` or WireGuard for the active connection. Its filename uses the first 15 characters of the agent ID. The file is readable and writable only by the current user.

## Options

- `--ranges`: comma-separated IP ranges to route through the WireGuard VPN.
- `--auto-ranges`: automatically set the ranges from the agent.
- `--loopback`: use the loopback interface with the `240.0.0.0/8` address range.
- `--exec` / `--no-exec`: execute WireGuard commands directly by default. Use `--no-exec` to print the commands and configuration path without running them.
- `--port`: local port to bind the WireGuard proxy.
- `--wg-public-key`: WireGuard public key, passed directly instead of via the generated configuration file.
- `--wg-private-key`: WireGuard private key, passed directly instead of via the generated configuration file.
- `--wg-ip`: WireGuard tunnel IP address, passed directly instead of via the generated configuration file.

> [!NOTE]
>
> The former `--range` and `--auto-range` spellings remain available as aliases.
