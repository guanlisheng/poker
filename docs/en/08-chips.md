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

| Rule | Details |
|---|---|
| Value range | 1 ~ 99,999,999 |
| Values above 100 | Must be non-zero first digit followed by zeros (e.g. 500, 1000, 10000) |

Avoid non-standard denominations like 333 or 777 that are hard to align on screen.

## Why limit the number of legends?

Maximum **5 chip legends** to avoid crowding the bottom of the screen:

```mermaid
timeline
    title Big-screen layout
    section Top
        Countdown : 4:32
    section Middle
        LEVEL 3
        SB 500 / BB 1000 / Ante 100
    section Bottom
        Chip legend : Red 5K · Blue 1K · Green 500 · White 200 · Black 100
```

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
