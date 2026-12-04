---
layout: page
title: "02 · Tournament management"
description: From blind templates to creating tournaments, running the floor and adjusting the rules.
permalink: /en/02-tournament/
---

# Tournament management: reuse the rules, then play

A tournament can be as simple as a name and a blind template, or it can adjust level lengths, breaks, the late-registration level and the paid places.

## From blank page to kick-off

1. Pick a blind template provided by the system, or one saved by your club.
2. Enter the tournament name, type and related settings.
3. Set the late-registration level, paid places and anything else you need.
4. Assign the display devices to this tournament in terminal management.
5. Check the big-screen information before starting.

## A template and a tournament are separate configurations

| | Blind Template | Tournament |
|---|---|---|
| Purpose | Reuse common tournament rules | A single actual match |
| Edit impact | Only affects newly created tournaments | Only affects this tournament |
| Relationship | Copied once at creation | Independent of template changes |

```mermaid
flowchart LR
    A[Blind Template] -->|Copied at creation| B(Tournament A)
    A -->|Copied at creation| C(Tournament B)
    A -.->|Later edits| D[Does not affect existing tournaments]
    B -.->|Adjust time / skip| E[Affects only Tournament A]
```

**Key point:** Once a tournament is created it is independent from the template. Changing the template will not affect already-created tournaments.

## Everyday operations during play

- Pause and resume
- Previous and next level
- Adjust the current level time
- Increase or decrease the player count
- Quick scoring
- Reset the tournament

A reset affects the current state and related statistics — always confirm which tournament you are acting on.

## How is tournament quota counted?

The club's tournament quota is the **maximum number of simultaneous tournaments**, not the total number of historical tournaments.

- **Counts against quota**: not started, running, or paused tournaments
- **Frees a slot**: when a tournament ends

If one tournament uses 1 slot, finishing it frees the slot for a new tournament.

## Suggested division of duties

- The owner manages club defaults and licensing.
- Day-to-day operators create tournaments, run the floor and assign terminals.
- Read-only members view tournament information.

[Continue reading: team collaboration]({{ '/en/10-permissions/' | relative_url }})

[Continue reading: terminal setup]({{ '/en/03-terminal/' | relative_url }})
