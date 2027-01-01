# Recon map: {{app}}

platform: {{browser | os | game}}       # auto-detected by /replica-recon, read by every other skill
platform_confidence: {{high | medium | low}}   # low means recon asked the user to confirm
Scope: {{the slice being cloned}}
For: {{who the clone is for}}
Date: {{YYYY-MM-DD}}

## Sources

| # | source | URL | notes |
| --- | --- | --- | --- |
| 1 | help center | | |

## Core loop

{{one sentence: the thing users pay for}}

## Screens

For `browser` / `os`:

| ID | screen | route / how to reach | purpose | key components | states seen |
| --- | --- | --- | --- | --- | --- |
| S01 | | | | | empty, filled, error |

For `game`:

| ID | scene / level / menu | how to reach it | purpose | key UI + gameplay | states seen |
| --- | --- | --- | --- | --- | --- |
| S01 | | | | | idle, active, paused, lost, won |

## Flows

```
F01 {{goal}}
    S01 -> S02 -> S03
    happy path clicks: {{n}}
    edge: {{cases}}
```

## Components

| component | variants | states | used on |
| --- | --- | --- | --- |
| Button | primary, secondary, ghost, danger | default, hover, focus, disabled, loading | all |

## Inferred data model

For `browser` (typical SaaS):

```
{{Entity}}  {{fields}}
            evidence: {{screen IDs, help articles}}
            confidence: high | medium | guess
```

For `os` (local-first or with sync): same shape, plus a note per entity
on whether it lives on-device, on the server, or both, and the
sync direction.

For `game`: list `Player`, `Enemy`, `Weapon`, `Item`, `Level`, `SaveSlot`
with their fields and which systems read / write them. `SaveSlot` is the
closest thing to a database model — describe its schema and version.

Relationships: {{User 1-n EventType, EventType 1-n Booking, ...}}

## Feature matrix

See `features.csv`. Must: {{n}}, should: {{n}}, could: {{n}}, skip: {{n}}.

## Out of scope (cannot or should not be cloned)

- {{licensed content, the network, partner deals, ...}}

## Size

Screens {{n}}, flows {{n}}, entities {{n}}. Hard parts: {{list}}. Size: {{S|M|L|XL}}.
