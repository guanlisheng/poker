---
layout: page
title: "01 · Blind clock"
description: Server-based timing, pause and resume, manual time adjustments and countdown calibration.
permalink: /en/01-clock/
---

# Blind clock: everyone sees the same progress

The biggest risk at a live event is not a countdown that is a few seconds short, but devices that disagree, leaving the host, the players and the screens out of step.

## Timing anchored to the level end time

In the current design, the server keeps the tournament state and the timing information for the current level, and each terminal calculates the remaining time from the target moment.

This differs from a simple timer that subtracts one second per tick in the browser: after a reload or a state refresh, the terminal recalculates the countdown from the latest timing information.

## Common operations

- **Pause and resume**: pausing freezes the tournament clock; resuming continues from the remaining time at the pause.
- **Jump a level**: move to the previous or next level as the floor requires.
- **Adjust duration**: extend or shorten the current level without rebuilding the whole blind structure.
- **Refresh the terminal**: recalibrate the display after fetching the latest state.

## What happens after the network recovers?

The terminal has to reconnect and fetch the latest state. Whether the screen keeps running during an outage, how much it shows, and how long recovery takes depend on the current terminal implementation and the network.

Run a network-recovery test before a real event instead of judging reliability from a demo environment.

## Pre-event checklist

1. Create a test tournament.
2. Start, pause and resume it.
3. Adjust the duration of the current level.
4. Jump a level and confirm the blind values change.
5. Refresh the terminal and check that it returns to the correct state.
6. Test reconnection under real network conditions.

[Continue reading: tournament management]({{ '/en/02-tournament/' | relative_url }})

[Continue reading: multi-screen sync]({{ '/en/09-realtime/' | relative_url }})
