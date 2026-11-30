---
layout: page
title: "09 · Multi-screen sync"
description: Tournament state updates, terminal sync, network recovery and multi-device deployments.
permalink: /en/09-realtime/
---

# Multi-screen sync: every terminal gets the latest state

At a permanent venue, the main screen, the bar screen and other displays may need to show the same tournament at the same time.

If each screen times the event independently or keeps its own state, inconsistencies are inevitable.

## One tournament state

In the current architecture, the console and the terminals work from the tournament state on the server. Terminals fetch the latest state and display the current level, blinds and remaining time.

## Push notifications and state refresh

The current design combines push notifications with periodic state checks:

- Terminals receive an update when the state changes.
- Terminals refresh after fetching the latest state.
- If a notification is missed, the next state check fetches the latest data again.

The actual delay depends on the network and the current implementation; "real time" does not mean zero latency under every network condition.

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

## What happens during a network outage?

Separate two questions: whether the local screen keeps displaying, and whether the correct state is restored after the network returns.

During an outage a terminal may be unable to fetch new information. It should reconnect and recalibrate afterwards.

Before production deployment, actually test:

1. Disconnect the terminal network temporarily.
2. Change the test tournament state in the console or on the server.
3. Restore the network.
4. Confirm that the terminal fetches the latest state.
5. Check that the countdown, level and blinds match.

## Why does explicit device binding matter?

Each terminal should clearly correspond to one tournament. That reduces mistakes when staff switch between tournaments.

[Continue reading: terminal setup]({{ '/en/03-terminal/' | relative_url }})

[Continue reading: team collaboration]({{ '/en/10-permissions/' | relative_url }})
