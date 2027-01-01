---
name: replica-recon
description: >-
  Reverse-engineers any software into a recon map: screen / scene inventory,
  user flows, component list, inferred data model and a feature matrix, from
  public pages, screenshots, store listings, gameplay videos, help docs and
  the user's own account or device. The first step of the Replica pack.
  Detects the platform (browser, os, game) and writes it to replica/recon.md
  so every downstream skill adapts. Use when the user says "clone this app",
  "reverse engineer X", "how does X work", "map out X", "what screens does X
  have", "I want to build my own version of X", "copy this app", "rebuild
  this game", or pastes an app's URL, App Store link, Steam link, or game
  build and wants to rebuild it.
license: MIT
compatibility: opencode, pi
metadata:
  opencode/slash: "true"
  opencode/autoinvoke: "false"
---

# replica-recon

Everything else in the pack builds from what this skill writes. A bad recon
map means a bad clone, so take the time here.

Output goes in the user's project:

```
replica/recon.md        the recon map (template: recon-map.md in this folder)
replica/features.csv    the feature matrix (template: features.csv in this folder)
replica/screens/        reference screenshots of the original. Never shipped.
```

## The rules, before anything else

This skill rebuilds **functionality and UX patterns**, clean-room style. It
studies what the app does and how a user moves through it. It does not take
anything the app owns.

- **Public sources and the user's own account only.** Never log into an
  account that is not the user's, never ask for a password, never get past a
  paywall or a login by any trick.
- **Reading, not scraping.** No crawlers, no bulk downloads, no loops. If a
  browser tool is connected to the user's own browser, read pages at human
  speed with the user present.
- **No source code, no private APIs.** Do not read or save the app's
  JavaScript bundles, decompile its binary, or log its network calls to copy
  endpoints. Public API docs are fine to read.
- **Check the terms.** Some products' terms forbid using an account to build a
  competing product. If the user's account is under terms like that, say so
  and work from public sources only.
- **Screenshots are reference.** They live in `replica/screens/`, are used to
  compare layouts, and never go into the clone.

## Step 1: scope

### Auto-detect the platform

Do not ask the user. Detect it from the signals in the user's input plus a
small first pass of reconnaissance. Three platforms, one of:

- **`browser`** — web apps, SaaS, PWAs, browser extensions.
- **`os`** — native apps (iOS, Android, macOS, Windows, Linux), CLI tools,
  system utilities, firmware.
- **`game`** — games built on a game engine (Unity, Unreal, Godot, etc.).

Detection signals, strongest first:

| signal | points to |
| --- | --- |
| URL host is `apps.apple.com/.../app/...` or `apps.apple.com/.../id<digits>` | `os` |
| URL host is `play.google.com/store/apps/details?id=...` | `os` |
| URL host is `store.steampowered.com/app/<digits>` or `steamcommunity.com/app/<digits>` | `game` |
| URL host is `epicgames.com/store/...`, `gog.com/game/...`, or `itch.io/game/...` | `game` |
| URL host is a public web domain (not a store) and the page renders in a browser | `browser` |
| User pastes an `.ipa` / `.apk` / `.dmg` / `.exe` / `.appimage` / `.pkg` / `.msi` / `.deb` / `.rpm` | `os` |
| User pastes a `.unitypackage`, `.pak` / `.utoc` / `.ucas` (Unreal), `.pck` (Godot), `.love` (LÖVE), or an engine project folder | `game` |
| Screenshots show iOS / Android / desktop OS chrome (status bar, nav bar, dock, title bar) | `os` |
| Screenshots show 3D scenes, levels, health bars, controller prompts, or engine splash (Unity / Unreal / Godot) | `game` |
| Source list includes Steam / Epic / itch metadata, gameplay videos, engine credits | `game` |
| Source list includes App Store / Play Store metadata, settings screens, platform HIG docs | `os` |
| Source list includes pricing tiers, API docs, web app walkthroughs | `browser` |

Algorithm:

1. If the user pasted a URL, scan the host first. App stores, Steam, Epic,
   GOG and itch are decisive — pick that platform immediately, high
   confidence.
2. Otherwise inspect the screenshots and any file types. Native binary
   extensions, engine asset extensions, and OS / game chrome in screenshots
   are decisive.
3. Otherwise look at the first reconnaissance pass (Step 2 sources): where
   the official site lives, whether the changelog is in a store, whether
   there are gameplay videos on YouTube.
4. Combine signals. If the strongest signal wins by a clear margin, write
   the platform to `recon.md` with `confidence: high`. If two platforms tie,
   or the strongest signal is only "probably", write `confidence: low` and
   ask the user to confirm one line.

Write the answer to `replica/recon.md` as two top-level fields:

```
platform: browser | os | game
platform_confidence: high | medium | low
```

Every downstream skill reads `platform:` and branches on it. If
`platform_confidence: low`, downstream skills mention the choice in their
output ("detected `browser` with low confidence — confirm or correct before
continuing").

### Slice and audience

After the platform is set (auto or confirmed):

1. **Which slice.** "All of Notion" is not a project. "Notion's pages, blocks
   and sharing" is. Default to the core loop: the one flow users pay for.
2. **Who it is for.** The user's own business, a niche, a product to sell.

## Step 2: list the sources

Build a sources table first, with a URL on every row. The right sources
depend on `platform:`:

### browser
| source | what it gives you |
| --- | --- |
| help center / docs | the most complete feature list there is, and the settings |
| pricing page | which features matter (they gate them) |
| changelog | what was added recently, what the team thinks is important |
| app store listing (if mobile-web wrapper) | screenshots of every key screen, the pitch, ratings |
| public walkthrough videos | real flows, click by click |
| marketing site | positioning, the core loop in their words |
| the user's own account | the real thing, every state, driven by the user |
| public API docs | the data model, almost for free |

### os
| source | what it gives you |
| --- | --- |
| App Store / Play Store / store page | screenshots of every key screen, pitch, ratings, version history |
| app's official site + manual | positioning, the core loop, settings, keyboard shortcuts |
| changelog / release notes | what was added recently, what the team thinks is important |
| public walkthrough videos | real flows, click by click |
| the app's Settings screen, every sub-screen | the real feature surface, screenshots, in-app help links |
| the user's own device running the app | the real thing, every state, driven by the user |
| platform docs (Apple HIG, Material Design, Windows UX Guide, KDE HIG) | what a "correct" native UI looks like |
| public API / SDK docs (if any) | the data model, integrations |

### game
| source | what it gives you |
| --- | --- |
| store page (Steam, Epic, App Store, Play, itch.io) | screenshots, trailers, the pitch, ratings, price |
| gameplay videos (YouTube, Twitch) | real flows, mechanics, progression, every screen |
| the studio's site + devlogs / dev diaries | design intent, the core loop, what they cut |
| wiki / fan site | the data model (items, levels, classes), lore |
| credits and engine readouts | which engine, which tools, which middleware |
| the user's own playthrough | the real thing, every state, every screen |
| engine docs (Unity Manual, Unreal Docs, Godot Docs) | how to express your recon in the chosen engine |

## Step 3: screen inventory

One row per screen, scene or level. IDs are stable: S01, S02... Every other
file refers to them. Adapt the row to the platform:

- **browser / os**: `ID | screen | route or how you get there | purpose | key components | states seen`
- **game**: `ID | scene / level / menu | how you reach it | purpose (loop, tutorial, hub, ...) | key UI + gameplay elements | states seen (idle, active, paused, lost, won)`

States matter: empty, loading, filled, error, permission denied, offline,
mobile, small viewport. For games: main menu, in-game HUD, pause, settings,
death, victory, end-of-level, multiplayer lobby. A state you did not record
is a state you will not build.

## Step 4: user flows

F01, F02... Each one is a goal and the screens, scenes or levels it passes
through:

- **browser / os**:
  ```
  F01 Guest books a meeting
      S07 booking page -> S08 pick a time -> S09 details form -> S10 confirmed
      edge: no slots this week, time zone differs, slot taken while filling the form
  ```
  Count the clicks / taps on the happy path. It becomes the number to beat.
- **game**:
  ```
  F01 Player completes the first dungeon
      S03 main menu -> S04 hub world -> S07 dungeon entrance -> S08 room 1
        -> S09 mini-boss -> S10 room 2 -> S11 boss -> S12 victory screen -> S13 loot
      edge: player dies, player skips the mini-boss, player runs out of healing items
  ```
  Count the meaningful steps (rooms, encounters, transitions). It becomes
  the pacing reference.

## Step 5: components

Every repeated UI part: buttons, inputs, date pickers, modals, tables, toasts,
nav. Name, variants, states, which screens use it. This becomes
replica-design's component list.

## Step 6: inferred data model

Entities, fields and relationships, each with its evidence and a confidence.
The shape of a "model" varies by platform:

- **browser / os** (typical SaaS / app with a database):
  ```
  Booking  id, event_type_id, start_at, end_at, guest_name, guest_email,
           status (confirmed | cancelled | rescheduled), answers (json)
           evidence: S09 form fields, S10 confirmation, help article "Cancel a booking"
           confidence: high
  ```
- **os** (local-first / offline-capable app): list entities that live on
  the device too — `LocalDocument`, `Draft`, `CachedItem` — and which fields
  sync to a server when one exists.
- **game**: list gameplay entities that drive systems — `Player`, `Enemy`,
  `Weapon`, `Item`, `Level`, `SaveSlot`. A `SaveSlot` schema (what gets
  persisted between sessions) is the closest thing to a database model.

Mark guesses as guesses. replica-architect turns this into a real schema
(or, for games, a real component / system layout in the chosen engine).

## Step 7: feature matrix

Write `replica/features.csv` (columns: feature, area, priority, original,
clone, notes). Priority is must / should / could. `clone` starts at `no` for
every row and gets filled in during the build. replica-diff scores it.

## Step 8: what cannot be cloned

List it honestly, as `skip` rows with a reason: licensed content (a music
catalogue, a stock library), the network and its users, data the app owns,
partner deals, hardware, regulated licences (banking, health). "Clone any
app" means the features and the flow, not what the app owns.

## Step 9: size it

Screens, flows, entities, and the hard parts (realtime, sync, payments,
calendar or email integrations, offline). Give a size: S (a weekend), M (a
few weeks), L (a quarter), XL (rescope it). No promises of a perfect clone.

## Output

`replica/recon.md` (with `platform:` at the top) and `replica/features.csv`,
then a five-line summary: the core loop, screen and flow counts, the three
hardest parts, what is out of scope, and the next step: `/replica-architect`
(or `/replica-build` directly if `platform: game` and the user is happy
with the recon map alone).
