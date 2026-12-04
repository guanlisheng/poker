---
layout: page
title: "10 · Team collaboration and roles"
description: The boundaries between club owners, day-to-day operators and read-only members.
permalink: /en/10-permissions/
---

# Team collaboration: different people, different jobs

Tournament management requires two things: accurate timing and protection against accidental changes.

```mermaid
graph TB
    subgraph Club[Club]
        O[Owner<br/>Full permissions<br/>Licence & members]
        Op[Operator<br/>Tournament ops<br/>Devices & daily tasks]
        R[Read-only<br/>View info]
    end
    style Club fill:none,stroke:none
    style O fill:#f1f8e9,stroke:#1769aa,color:#101828
    style Op fill:#fff3e0,stroke:#e67e22,color:#101828
    style R fill:#f5f5f5,stroke:#9e9e9e,color:#424242

    Club --- O
    Club --- Op
    Club --- R
```

## Owner

Full management permissions for the club:

- Basic club settings
- Default blind templates, themes, voice and chip legend
- Member add & role changes
- Licence code redemption
- Club resource management

## Day-to-day operators

Suitable for the manager on duty, shift staff or other authorised members.

Can execute:

- Create tournaments, adjust matches (start/pause/skip levels)
- Terminal device assignment
- Temporary per-tournament config changes

**Cannot execute:** club-level config, member management, licence codes. These are owner-only.

## Read-only members

Can view tournament info and terminal status but cannot modify any match data.

Suitable for people who need to follow progress without participating in operations.

## Access after expiry

After the licence expires, the club enters **read-only mode**: you can log in and view all data, but cannot create or edit tournaments or devices. Renewing restores full write permissions.

## Multi-club isolation

One account can join multiple clubs. Permissions for each club are evaluated independently; data does not mix.

## Device control boundaries

Remote-control or terminal shortcuts should only affect the tournament bound to that terminal. Check the binding before use so you do not pause, jump a level or change the player count of the wrong tournament.

[Continue reading: FAQ]({{ '/en/11-faq/' | relative_url }})
