---
layout: page
title: "09 · Multi-screen sync"
description: Tournament state updates, terminal sync, network recovery and multi-device deployments.
permalink: /en/09-realtime/
---

# Multi-screen sync: every terminal displays the latest state

At a permanent venue, the main screen, the bar screen and other displays can all show the same tournament simultaneously.

## System Architecture

```mermaid
graph TD
    S[Server<br/>Tournament State] --> C[Console<br/>Control]
    S --> T1[Terminal A<br/>Main Screen]
    S --> T2[Terminal B<br/>Bar Screen]
```

Both the console and terminals read from the same tournament state on the server. After the console changes the state, terminals receive updates through **push notifications + periodic polling**.

## Dual保障: Push + Polling

```mermaid
flowchart LR
    A[State Change] --> B[Push Notification]
    B --> C{Reached?}
    C -- Yes --> D[Refresh Display]
    C -- No --> E[Periodic Polling]
    E --> F[Detect Change]
    F --> D
```

- **Push notification**: terminals are notified immediately when the state changes
- **Periodic polling**: fallback mechanism to catch any missed updates

Actual delay depends on network conditions; "real time" does not mean zero latency.

## Which operations affect the display?

Including but not limited to:

- Start, pause and resume
- Previous and next level
- Adjusting the current level time
- Changing the theme
- Editing prize copy
- Turning the chip legend on or off
- Changing voice settings

The exact sync scope follows the current implementation.

## Network outage and recovery

```mermaid
flowchart LR
    A[Normal Sync] -->|Network Down| B[Terminal Keeps Last Frame]
    B -->|Network Up| C[Reconnect Server]
    C --> D[Fetch Latest State]
    D --> E[Recalibrate Countdown & Level]
    E --> A
```

During an outage the terminal holds the last displayed frame but cannot fetch updates. After the network recovers it reconnects and recalibrates automatically.

**Recommended outage test:**

1. Temporarily disconnect the terminal network
2. Change the test tournament state in the console (e.g. skip a level)
3. Restore the network
4. Confirm the terminal fetches the latest state
5. Check that the countdown, level and blinds match

## Why does explicit device binding matter?

Each terminal should clearly correspond to one tournament. That reduces mistakes when staff switch between tournaments.

[Continue reading: terminal setup]({{ '/en/03-terminal/' | relative_url }})

[Continue reading: team collaboration]({{ '/en/10-permissions/' | relative_url }})
