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

Templates exist to reuse common tournament rules.

In the current design, creating a tournament copies the level structure from the template. Editing the template afterwards should not overwrite the level table of a tournament that has already started.

If a running tournament needs a longer level, adjust that tournament directly instead of editing the shared template for everyone.

## Everyday operations during play

- Pause and resume
- Previous and next level
- Adjust the current level time
- Increase or decrease the player count
- Quick scoring
- Reset the tournament

A reset affects the current state and related statistics, so confirm which tournament you are acting on. The exact reset behaviour follows the current version's interface.

## How is tournament quota counted?

Club tournament quota is a licence allowance, not the total number of historical tournaments you may create.

Under the current rules, tournaments that have not started, are running or are paused count against the quota; finished or deleted tournaments free their slot. The exact statuses and deletion behaviour follow the current version.

## Suggested division of duties

- The owner manages club defaults and licensing.
- Day-to-day operators create tournaments, run the floor and assign terminals.
- Read-only members view tournament information.

[Continue reading: team collaboration]({{ '/en/10-permissions/' | relative_url }})

[Continue reading: terminal setup]({{ '/en/03-terminal/' | relative_url }})
