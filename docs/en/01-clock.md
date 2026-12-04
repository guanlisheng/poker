---
layout: page
title: "01 · Blind clock"
description: Server-based timing, pause and resume, manual time adjustments and countdown calibration.
permalink: /en/01-clock/
---

# Blind clock: everyone sees the same progress

The biggest risk at a live event is not a countdown that is a few seconds short, but devices that disagree, leaving the host, the players and the screens out of step.

## Timing anchored to the level end time

The server maintains the tournament state and the **target end time** for each level; terminals calculate the remaining time from this fixed moment.

```mermaid
graph LR
    S[Server<br/>Level target times]
    T1[Terminal A — Main screen<br/>4:32 left]
    T2[Terminal B — Bar screen<br/>4:32 left]
    S --> T1
    S --> T2
```

After a refresh or reconnection, each terminal fetches the target time and **recalculates the countdown**, so no cumulative drift occurs.

> **How this differs from a normal timer:** A regular timer counts down by one per second. After a network interruption it may have already lost time. Xigua Daping recalculates from the fixed target moment every time, avoiding this drift.

## Common operations

- **Pause and resume**: pausing freezes the tournament clock; resuming continues from the remaining time at the pause.
- **Jump a level**: move to the previous or next level as the floor requires.
- **Adjust duration**: extend or shorten the current level without rebuilding the whole blind structure.
- **Refresh the terminal**: recalibrate the display after fetching the latest state.

## What happens after the network recovers?

The terminal reconnects and fetches the latest state, auto-calibrating upon reconnection.

Run a network-recovery test before a real event.

## Pre-event checklist

1. Create a test tournament.
2. Start, pause and resume it.
3. Adjust the duration of the current level.
4. Jump a level and confirm the blind values change.
5. Refresh the terminal and check that it returns to the correct state.
6. Test reconnection under real network conditions.

[Continue reading: tournament management]({{ '/en/02-tournament/' | relative_url }})

[Continue reading: multi-screen sync]({{ '/en/09-realtime/' | relative_url }})
