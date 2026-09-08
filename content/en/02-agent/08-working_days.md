---
title: Working days
description: Agent working days feature
weight: 8
---

Working-days scheduling limits the agent's network activity to a configured daily window on weekdays. Outside that window, the agent pauses network activity and resumes automatically at the next permitted start time.

## Quick usage

```yaml
only-working-days: true
working-day-start: '09:00'
working-day-end: '17:00'
working-day-timezone: Europe/Paris
```

## Behavior

- If the agent starts outside working hours, it waits until the next start time.
- Saturdays and Sundays are always non-working days and cannot be configured.
- If the next start time falls on a weekend, the agent waits until Monday.

## Options

- `--only-working-days`: enable working-days scheduling.
- `--working-day-start`: time at which the agent resumes network activity, in 24-hour `HH:MM` format.
- `--working-day-end`: time at which the agent pauses network activity, in 24-hour `HH:MM` format.
- `--working-day-timezone`: timezone used to interpret the start and end times, for example `Europe/Paris`.

## Keeping the system awake

The agent can also prevent the host from sleeping or locking while it is running, which helps keep it reachable during the working period.

- `--keep-awake`: prevent the system from sleeping or locking.
