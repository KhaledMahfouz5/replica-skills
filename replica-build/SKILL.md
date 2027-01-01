---
name: replica-build
description: >-
  Rebuilds a clone from the recon map, the architecture and the design
  system. For browser apps, screen by screen with the primitives. For native
  / OS apps, screen by screen with the platform-native UI framework. For
  games, scene by scene with the engine's systems and assets. Always writes
  every line fresh — never the original's code, assets or copy. Use when
  the user says "build the clone", "build screen S07", "start building",
  "rebuild this screen", "implement the booking page", "build the level",
  "implement the player controller", or after /replica-design.
license: MIT
compatibility: opencode, pi
metadata:
  opencode/slash: "true"
  opencode/autoinvoke: "false"
---

# replica-build

Reads `replica/recon.md`, `replica/architecture.md`, `replica/design/`.
Updates `replica/features.csv` (the `clone` column) and keeps
`replica/build-log.md`.

## Platform check

Read `platform:` from `replica/recon.md`. Branch every step on it. The
build surface differs: `browser` builds screens with components and a data
layer; `os` builds screens with a native UI framework; `game` builds
scenes, systems and assets in a game engine.

## The rules

- **Clean room.** Every line of code is written here, from the recon map and
  the specs. Never paste the original's HTML, CSS, JavaScript, SVGs or
  images, never load anything from its domain or CDN, never "view source and
  adapt".
- **Your words.** Write every label, button, empty state and email fresh.
  Matching what a button does is parity. Matching its sentence is copying.
- **Tokens only.** No raw hex or pixel values in components. If a value is
  missing, add it to the tokens.
- **Honor the UNIX design check.** Keep the component boundaries, contracts
  and policy/mechanism split in `replica/architecture.md`: one thing per
  part, clean inputs and outputs, knowledge in data, loud failure, no
  speculative abstractions. If a boundary is wrong while building, fix the
  architecture first.

## Step 1: the shell

### browser

Routing for every screen in the inventory (stub pages are fine), the layout
(nav, header, sidebar), tokens wired in, the primitives from replica-design,
and seed data so screens have something real to show. Commit.

### os

The app project, the navigation graph (NavigationStack on iOS,
NavHost on Compose, etc.), the platform-native theme wired in, the
primitives from replica-design, and seed data on the device so screens
have something real to show. Build and run on the simulator / emulator
before moving on. Commit.

### game

The engine project, the boot scene / main menu, the input system wired up
(keyboard, mouse, gamepad, touch), the art-bible palette in the rendering
settings, and the player controller (or a placeholder) so a level can be
played end to end. Commit.

## Step 2: the vertical slice

The core loop from the recon map, end to end, before anything else. Ugly is
fine. Working is the point.

### browser

For a booking app: create an event type, open the public page, book a slot,
see it on the dashboard. If replica-backend has not run yet, use the seed
data and a fake data layer with the same function signatures, so swapping
in the real one changes no screen code.

### os

For a booking app: launch, sign in (or skip), create an event type, open
the public page, book a slot, see it in the in-app list. If
replica-backend has not run yet, use a fake data layer with the same
repository interfaces.

### game

For an action-RPG: launch, hit play, walk through the hub, enter the
first dungeon, defeat one enemy, pick up one item, return to hub. If
replica-backend has not run yet (rare for games), stub the save system.

## Step 3: screen by screen (or scene by scene)

Work in the order of `architecture.md`. For each screen / scene:

### browser / os

1. Read its row in the recon map: purpose, components, states, which flows
   pass through it.
2. Look at the reference screenshot for layout and hierarchy. Not for pixels.
3. Build it with the primitives. Real data from the data layer.
4. **Every state**: empty, loading (skeletons, not spinners, if the original
   does), filled, error, no permission, long content (a 60 character name),
   mobile width (and on `os`, the platform-mandated sizes).
5. Basics, every time: semantic HTML / native view, labels on inputs,
   keyboard reachable, visible focus, images with alt text. For `os`,
   VoiceOver / TalkBack labels and Dynamic Type / font scaling.
6. Set the matching rows in `features.csv` to `yes` or `partial` (with a note).
7. Screenshot it at the same viewport as the reference into
   `replica/clone-screens/S07.png` for replica-diff.
8. One commit per screen: `build: S07 booking page`.

### game

1. Read its row in the recon map: scene purpose, mechanics, systems, which
   flows pass through it.
2. Look at the reference screenshot or video for layout and pacing.
3. Build it with the systems and assets. Real data from the runtime.
4. **Every state**: idle, active, paused, lost, won, transition. Plus
   loading between scenes and the menu state.
5. Basics, every time: deterministic frame rate (no hitching on first
   run), input responsiveness (no input lag), accessible text (legible
   contrast, scalable HUD type), save/load integrity.
6. Set the matching rows in `features.csv` to `yes` or `partial` (with a note).
7. Screenshot or capture a short video of the scene into
   `replica/clone-screens/S07.png` (or `.mp4`) for replica-diff.
8. One commit per scene: `build: S07 first dungeon`.

## Definition of done, per screen (or scene)

### browser

- [ ] every state from the recon map, plus empty, error and loading
- [ ] works at 390px and 1440px wide
- [ ] keyboard only: can complete the flow
- [ ] no console errors
- [ ] no hard-coded copy borrowed from the original
- [ ] features.csv updated
- [ ] screenshot saved for diff

### os

- [ ] every state from the recon map, plus empty, error and loading
- [ ] works at the platform-mandated screen sizes (e.g. iPhone SE + iPhone
      15 Pro Max for iOS; a phone and a tablet for Android)
- [ ] VoiceOver / TalkBack can complete the flow
- [ ] no crashes, no console / log errors
- [ ] no hard-coded copy borrowed from the original
- [ ] privacy manifest accurate
- [ ] features.csv updated
- [ ] screenshot saved for diff

### game

- [ ] every state from the recon map, plus paused, lost and won
- [ ] hits the engine's target frame rate on the minimum-spec target device
- [ ] gamepad / keyboard / touch can complete the loop
- [ ] no engine errors, no missing-asset warnings
- [ ] no assets borrowed from the original
- [ ] save / load round-trips
- [ ] features.csv updated
- [ ] screenshot or capture saved for diff

## Step 4: the build log

`replica/build-log.md`, one line per screen: ID, date, done or partial, what
is missing, what was harder than expected. When a feature is bigger than it
looked, say so in the log and in the chat. Do not quietly ship half of it.

## When you are stuck on how something works

Go back to the original as a user: read its help article, watch its public
walkthrough, use the user's own account. Do not dig into its code or network
calls. Then build your own version of the behaviour.

## Output

Screens / scenes built, the feature matrix updated, screenshots saved, and
a summary: units done of total, must-haves done of total, what is next.
Then `/replica-backend` if the data layer is still fake, else
`/replica-test`.
