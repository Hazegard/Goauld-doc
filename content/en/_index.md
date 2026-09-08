---
title: Documentation
linkTitle: Docs
menu: { main: { weight: 20 } }
type: 'docs'
weight: 20

cascade:
  - target:
      path: '/blog/**'
    type: 'blog'
    # set to false to include a blog section in the section nav along with docs
    toc_root: true
  - target:
      path: '/**'
      kind: 'page'
    type: 'docs'
  - target:
      path: '/**'
      kind: 'section'
    type: 'docs'
  - target:
      path: '/**'
      kind: 'section'
    type: 'home'
---

Goauld is a remote access and tunneling framework for authorized security assessments and other controlled environments where direct inbound access is not available.

The agent makes an outbound connection to the server. The operator uses `tealc` to discover agents and open SSH sessions, file transfers, proxies, and forwards through that connection.

## Choose a path

| I want to... | Start here |
| --- | --- |
| Run a complete multi-machine setup | [Quick start]({{< ref "01-general/01-quick_start" >}}) |
| Deploy the server | [Server deployment]({{< ref "03-server/02-deployment" >}}) |
| Deploy an agent | [Agent deployment]({{< ref "02-agent/09-deployment" >}}) |
| Connect to an existing agent | [Client guide]({{< ref "04-client/_index" >}}) |
| Operate a fleet of agents | [Operations guide]({{< ref "05-operate/_index" >}}) |
| Troubleshoot a connection | [Troubleshooting]({{< ref "06-troubleshooting/_index" >}}) |
| Understand the design | [Architecture]({{< ref "01-general/05-architecture" >}}) |
| Build or modify Goauld | [Developer guide]({{< ref "07-develop/_index" >}}) |

## The three components

- **Server**: the publicly reachable broker and operator API.
- **Agent**: the program running on the target machine. It initiates the outbound connection and exposes SSH-based services through it.
- **Client (`tealc`)**: the operator tool for connecting to agents, managing them, and compiling agent binaries.

The [architecture overview]({{< ref "01-general/05-architecture" >}}) explains how these components communicate.

![Goauld TUI showing connected agents](04-client/02-tui/TUI.png)

## Capabilities

The main agent features are:

- Cross-platform (Windows, Linux and macOS)
- SSH encapsulation over multiple transports:
  - Direct SSH
  - TLS
  - QUIC
  - WebSocket
  - HTTP
  - DNS
- Support for egress proxies, with automatic NTLM/Kerberos authentication when required by the proxy itself
- Automatic NTLM/Kerberos application-level authentication when the targeted application requires it
- Exposes SOCKS and HTTP proxies, which can themselves route through an upstream HTTP proxy
- Full-blown interactive shell
- Copy files via integrated SCP, rsync, or rclone
- Tun interface using an integrated virtual WireGuard embedded in the agent
- Agent binding: the agent can open a local port for the client to connect to
- Agent relaying

## Demo

<video width="90%" controls autoplay muted>
    <source src="Demo.webm" type="video/webm">
    Your browser does not support the video tag.
</video>

Operational traffic such as shells, file transfers, proxies, and forwards is carried through an outbound SSH connection. A separate Socket.IO control channel carries registration, heartbeats, metadata, and control instructions. Both connections are initiated by the agent; neither requires inbound access to the target machine.
