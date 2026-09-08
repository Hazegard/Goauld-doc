---
title: Audit mode
description: Goauld client audit mode
weight: 9
---

This option enables redaction of sensitive information displayed on the TUI, providing privacy during demonstrations or shared sessions.

## Quick usage

```bash
tealc tui --audit-mode
```

## Scope

Audit mode redacts sensitive values displayed by the TUI. It does not change server or agent logging, network traffic, command output outside the TUI, or files written by session logging.

![Audit mode redacting sensitive information in the TUI](audit-mode.png)

## Option

- `--audit-mode`: available only on the `tui` subcommand.

## Limitation

Treat audit mode as a presentation aid, not as a security boundary. Review the screen before sharing or recording it because newly added fields may require explicit redaction support.
