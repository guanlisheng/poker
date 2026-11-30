---
layout: page
title: "08 · Chips and legend"
description: Chip colours, values, styles and per-tournament overrides for the big-screen legend.
permalink: /en/08-chips/
---

# Chips and legend: make values easier to recognise

For a first-time player, differently coloured chips are not necessarily intuitive.

A big-screen legend can show chip colours and values and cut down repeated explanations on the floor.

## Club-level settings

In the current design a club can set a default legend:

- Chip colours
- Corresponding values
- Whether to use the club logo everywhere
- Chip appearance style

The documented styles include dashed, solid, double ring, metallic and minimal full colour. The exact options follow the interface.

## Value rules

The current documentation sets the value range from 1 to 99,999,999; values above 100 must have a non-zero first digit followed by zeros, such as 500, 1000 and 10000.

This avoids hard-to-recognise non-standard denominations.

## Why limit the number of legends?

The current product allows at most 5 chip legends, so the bottom of the screen does not become crowded.

Choose the chips actually in play rather than adding colours for visual effect.

## Per-tournament overrides

Special events can override the default legend within the supported range.

If a tournament does not need a legend, turn it off for that tournament. The exact behaviour follows the current version.

## Numeric precision

Large numbers need care in the browser. The current design passes these values as text to avoid problems caused by JavaScript numeric precision limits.

## Configuration advice

- Keep colours consistent with the physical chips.
- Ensure enough contrast between text and background.
- Check legend clarity on the target TV.
- Do not let the legend crowd the main countdown area.

[Continue reading: themes and visuals]({{ '/en/06-themes/' | relative_url }})
