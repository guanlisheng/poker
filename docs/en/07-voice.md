---
layout: page
title: "07 · Voice announcements"
description: Pre-level reminders, post-level announcements, voice selection and per-device mute.
permalink: /en/07-voice/
---

# Voice announcements: fewer repeated calls on the floor

"Players, please note: the next level starts soon."

When players cannot watch the screen constantly, spoken reminders help everyone keep up with the tournament.

## Two announcement points

**Pre-level reminder**

Announced before the current level ends, telling players which level and blinds are coming. The lead time can be configured from the available options; the current default is 30 seconds.

**Post-level announcement**

Announced after the level changes, confirming that the tournament has entered a new stage.

The two options can be configured independently.

## Voice options

The current product documentation lists voices such as Yunjian, Yunxi, Xiaoxiao and Xiaoyi. The voices actually available depend on the current speech engine and service configuration.

Audition any voice in the real venue; numbers must still be intelligible in a noisy room.

## Three configuration layers

```mermaid
graph LR
    CL[Club Default]
    TO[Single Tournament<br/>Optional override]
    DV[Single Device<br/>On/off switch]
    CL --> TO
    TO --> DV
```

| Layer | Scope | Typical use |
|---|---|---|
| **Club default** | All tournaments & devices | Unified reminder time & voice |
| **Single tournament** | Overrides club default | Temporarily disable voice for one event |
| **Single device** | Per-device switch | Main screen on, secondary screen muted |

## Custom announcement copy

If the current version offers template editing, use only the placeholders the interface allows. Do not add unsupported fields; check the preview or validation result before saving.

## When should you mute?

- The room already announces everything over the PA.
- Several screens share one space and would repeat each other.
- The event is on a break and the room should stay quiet.
- A terminal only displays and never speaks.

## Testing before the event

1. Check the terminal volume.
2. Test the pre-level reminder.
3. Test the post-level announcement.
4. Check that muted devices still show the correct tournament.
5. Confirm that the TV or browser settings do not silence the audio unexpectedly.

[Continue reading: multi-screen sync]({{ '/en/09-realtime/' | relative_url }})
