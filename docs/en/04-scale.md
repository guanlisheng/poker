---
layout: page
title: "04 · Club sizing"
description: Plan the right setup for your table count, display devices and need to run tournaments in parallel.
permalink: /en/04-scale/
---

# From a home game to a permanent venue

Do not buy hardware before deciding how it will be used. First confirm how many tournaments you need to display, who controls them and how the venue network is deployed.

## Home games

**Start with one screen.**

- Choose a standard blind template.
- Use a TV, projector or device you already have.
- Decide whether voice announcements suit your group.
- Run one complete test before thinking about custom themes.

Home games need a clear clock and simple operation; you do not have to configure every feature on day one.

## Small clubs

**Standardise your common settings first.**

```mermaid
graph LR
    subgraph _small[Small Club]
        direction TB
        T1[Main screen<br/>Tournament A]
        T2[Bar screen<br/>Tournament A]
    end
    style _small fill:none,stroke:none
    style T1 fill:#f1f8e9,stroke:#1769aa,color:#101828
    style T2 fill:#f1f8e9,stroke:#1769aa,color:#101828
```

1–2 terminals · 1–3 parallel tournaments

- Save frequently used blind structures as templates.
- Agree on a chip legend and a default theme.
- Give the main screen, bar screen and other devices clear names.
- Clarify who can edit tournaments and who only views them.

If you need to run several tournaments at once, confirm that your licence supports that many in parallel.

## Multi-screen venues

**Plan the tournament-to-terminal mapping first.**

```mermaid
graph TB
    subgraph _venue[Multi-screen Venue]
        direction LR
        T1[Main screen<br/>Tournament A]
        T2[Area B<br/>Tournament B]
    end
    C[Console<br/>Control panel]
    style _venue fill:none,stroke:none
    style T1 fill:#f1f8e9,stroke:#1769aa,color:#101828
    style T2 fill:#f1f8e9,stroke:#1769aa,color:#101828
    style C fill:#e8f5e9,stroke:#42652e,color:#101828

    C --> T1
    C --> T2
```

Each terminal should be explicitly bound to its target tournament in the console, so staff do not pick the wrong one under pressure.

Add device naming, network checks, voice volume and tournament templates to the pre-event checklist.

## Larger events

For multiple clubs, long series or many terminals, focus on:

- Concurrent tournament and device quota
- Roles and cross-club isolation
- Maintenance of shared templates
- Network failure recovery
- Licensing, renewal and device revocation

## Work out the real requirements first

| Requirement | Question to confirm |
| --- | --- |
| One TV showing one tournament | Basic terminal pairing and tournament creation |
| Several TVs showing the same tournament | Whether one tournament can be shown on several terminals |
| Different tournaments in different areas | Whether the licence supports the required number of parallel tournaments |
| Several people managing together | Whether the roles match the floor duties |
| Long-term permanent setup | Stability and maintenance cost of the browser or TV app |

The trial includes 1 device and 1 tournament slot. Production limits depend on your licence.

[Learn about trial rules]({{ '/en/05-trial/' | relative_url }})

[See pricing and trial details]({{ '/en/pricing/' | relative_url }})
