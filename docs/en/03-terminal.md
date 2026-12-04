---
layout: page
title: "03 · Terminal setup"
description: Show tournament information on a big screen via a TV browser, Android TV or Apple devices.
permalink: /en/03-terminal/
---

# Terminal setup: turn a TV into a tournament screen

The big screen displays; the console controls. You do not have to buy the same hardware for every screen.

## Browser terminal

Start with a browser on a TV, streaming box, computer or tablet:

[https://poker.nkucyd.cn/terminal](https://poker.nkucyd.cn/terminal)

If the page asks you to wait for pairing, follow the pairing details the terminal page actually shows.

## Pairing flow

```mermaid
sequenceDiagram
    participant T as Terminal (TV)
    participant M as Console
    participant S as Server
    T->>S: Start up, get pairing code + QR
    T->>T: Show "Waiting for pairing…"
    M->>S: Enter pairing code
    S-->>M: Bound successfully, device named
    M->>S: Assign terminal to tournament
    S->>T: Push tournament state
    T->>T: Display match screen
```

**Pairing codes are valid for 30 minutes and can only be used once.**

## Three display options

| Option | Best for | Notes |
|---|---|---|
| **Android TV app** | Permanent installations | Standalone app, stable |
| **AirPlay** | Temporary casting | Uses existing Apple devices |
| **Browser** | Flexible access | Open a webpage, works on many devices |

### Android TV app

Suited to venues with a compatible Android TV or streaming box that want a permanent installation.

### AirPlay

Suited to temporary setups that already have an iPhone, iPad and a compatible receiver.

> **Note:** Screen mirroring casts your entire phone/tablet screen, including possible notifications and the admin interface. Consider using the browser terminal or native casting instead.

### Browser

Open [terminal](https://poker.nkucyd.cn/terminal) to connect. Validate browser version, full-screen behaviour, sleep mode and network recovery.

## Can one device be reassigned to another tournament?

Yes. A paired terminal can be reassigned in the console without re-pairing.

## Pre-event acceptance checklist

- The terminal opens and keeps running.
- Pairing and tournament assignment work.
- Numbers are readable from the furthest table.
- Pause, resume and level jumps sync correctly.
- Voice volume suits the room.
- The device recovers as expected after sleep and network loss.

[Continue reading: multi-screen sync]({{ '/en/09-realtime/' | relative_url }})

[Read the big-screen guide]({{ '/en/blog/poker-tournament-big-screen/' | relative_url }})
