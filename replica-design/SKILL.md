---
name: replica-design
description: >-
  Rebuilds a design system for a clone — for browser apps as tokens plus
  component specs with a WCAG contrast checker; for native / OS apps as a
  platform-native design system (Apple HIG, Material Design, Windows UX,
  KDE HIG, etc.) plus tokens; for games as an art bible (palette, type,
  iconography, sprite specs, UI components rendered in-engine). Uses
  original assets replaced with open equivalents. Use when the user says
  "match the design", "rebuild the design system", "get the colours and
  fonts", "make it look like X", "design tokens for my clone", "art style
  for the game", "HIG mapping", "Material Design mapping", or after
  /replica-architect.
license: MIT
compatibility: opencode, pi
metadata:
  opencode/slash: "true"
  opencode/autoinvoke: "false"
---

# replica-design

Reads `replica/recon.md` and the screenshots in `replica/screens/`. Writes
design tokens, component specs and primitives — the format depends on
`platform:`.

```bash
python3 contrast.py replica/design/tokens.json     # every text pair, WCAG ratio (browser / os)
```

## Platform check

Read `platform:` from `replica/recon.md`. Branch every step on it.

## The rules

What you rebuild is the **system**: the roles, the scale, the patterns, the
way a form or a modal behaves. Those are not ownable, and users expect them.
What you never take:

- **Logos, icons, illustrations, photos, sounds.** Use an open icon set
  (Lucide, Phosphor, Heroicons, Tabler, all MIT or similar) and make or
  commission your own illustrations. Do not trace theirs.
- **Licensed fonts.** If the original uses a paid or proprietary font, pick
  an open one with the same job: Inter, Geist, IBM Plex, Manrope, Source Serif.
- **Their copy.** Every label and empty state gets written fresh.
- **Their brand colour.** Record it as a role (`accent`), use a neutral
  placeholder now, and replica-brand gives you your own. The signature colour
  plus the signature layout is trade dress, and it changes before launch.

## Step 1: measure, do not guess

From the screenshots (zoom in, use a colour picker on the user's machine):

### browser / os

- **Colour roles**, not colours: bg, surface, border, border-input, text,
  text-muted, accent, on-accent, danger, success, warning. Count how many
  greys the app really uses. Usually 5 to 7.
- **Type scale**: sizes, line heights, weights. Snap to a scale (12, 14, 16,
  20, 28, 40 is common). Note the font category, not the font file.
- **Spacing**: measure gaps between elements. It is almost always a 4 or 8
  base. Write the scale.
- **Radius, shadow, motion**: two or three of each.
- **Layout**: max content width, grid, breakpoints, sidebar width, header height.

For `os`, also note how the app maps to the platform's design language
(Apple HIG, Material Design, Windows UX, KDE HIG). A Mac clone on Mac
should look at home; a clone that ignores HIG will feel wrong even if the
colours match.

### game

- **Palette**: the in-game colours and which scene they map to. Note the
  hero accent (the colour a screenshot is remembered by) — it will be
  replaced by replica-brand, but only as the brand colour, not as the
  scene palette.
- **Type**: any UI typefaces (menus, HUD, dialogue) and the font category.
- **Iconography**: button prompts, in-world icons. Replace with open
  icon sets as on other platforms.
- **Sprite / asset specs**: pixel art vs. vector, target aspect ratio,
  typical sprite sheet size, animation frame counts.
- **Lighting & mood**: time of day per scene, fog, post-processing, colour
  grading.
- **UI rendered in-engine**: HUD, menus, dialogue boxes. Note typography
  and how text scales.

## Step 2: write the tokens

### browser

Fill `tokens.json`. Keep the role names. replica-brand only changes values.
Generate `tokens.css` as custom properties and map them into Tailwind's theme
so components use `bg-surface text-muted`, never raw hex.

Add a `pairs` list for every text and background combination the app uses,
then:

```bash
python3 contrast.py replica/design/tokens.json
```

AA is the floor: 4.5:1 for body text, 3:1 for large text and for input
borders and focus rings. It exits 1 on a failure. Fix it in the tokens, not
per component.

### os

Write the same tokens, but the consumer is the platform-native design
system, not Tailwind:

- **iOS / macOS** — write an `Assets.xcassets` colour set per role, or a
  Swift package that exposes `Color(.bgSurface)`, `Color(.textMuted)`, etc.
  The SwiftUI / AppKit views consume these.
- **Android** — write a Compose `MaterialTheme` (`lightColorScheme`,
  `darkColorScheme`) and a `themes.xml` with named colours.
- **Cross-platform (Flutter / RN / KMP)** — write a tokens file in the
  cross-platform format (e.g. Flutter `ThemeData`, RN `theme.js`) and
  generate per-platform files.

The `contrast.py` script still applies — same AA rules.

### game

Tokens here are visual, not CSS. Write an `art-bible.md`:

- Palette as named roles (`bg_dungeon`, `bg_overworld`, `accent_enemy`,
  `accent_pickup`, `ui_text_primary`, `ui_text_muted`, `danger`, `success`).
- A sprite sheet spec per category (size, frames, anchor, pivot).
- The HUD type scale and font.
- The mood / lighting recipe per scene.
- A "do not change" list: things the brand can swap (logo, UI type) and
  things it cannot (scene palette, character silhouette).

Contrast matters: any HUD text over a scene must hit AA on the worst-case
background. Sample the scene, compute the contrast against the text
colour, document it.

## Step 3: component specs

For every component in the recon list, one block in `components.md`. The
block format is platform-specific.

### browser / os

```
Button
  variants  primary, secondary, ghost, danger
  sizes     sm 32px, md 40px, lg 48px
  states    default, hover, active, focus-visible (2px ring, accent), disabled, loading
  tokens    bg accent, text on-accent, radius md, font sm/600
  a11y      real <button>, visible focus, loading keeps the label for screen readers
  used on   S02, S07, S09
```

Every state the recon saw, plus the ones it should have: focus, disabled,
loading, error, empty. Keyboard and screen reader behaviour is part of the
spec. For `os`, also note the platform-native counterpart (SwiftUI `Button`,
Compose `Button`, etc.) and the HIG-mandated padding / minimum hit area.

### game

```
HUD_HealthBar
  variants  full, low (last 25%), zero
  states    idle, damage-flash, regen, hidden (in cutscene)
  tokens    bg hud_bg, fill danger, text ui_text_primary
  input     takes a current and max HP, animates over 200 ms
  a11y      colour-blind safe (icon shape, not colour only)
  used on   S08, S11 (in-level HUD)
```

Every state the recon saw, plus the ones it should have: idle, active,
disabled, error, empty. Input and animation behaviour is part of the spec.

## Step 4: build the primitives

### browser

Build the components in code once, in isolation (a `/design` route or
Storybook), before any screen. Use an accessible base if the stack has one
(Radix, shadcn/ui, React Aria). Screenshot the page. That is the design
system check.

### os

Build the components in a sandbox app or preview module, before any real
screen. For SwiftUI, use a `Previews` block. For Compose, use
`@Preview`. Screenshot at the platform's reference device size (iPhone 15
Pro, Pixel 8, etc.) and at the desktop reference (1440x900 or
platform-mandated). That is the design system check.

### game

Build the components in an in-engine sandbox scene, before any real level.
Render at the engine's reference resolution. Capture a screenshot. That is
the art-direction check.

## Output

The primitives built and a contrast report with zero AA failures. Files:

- `browser`: `tokens.json`, `tokens.css`, the Tailwind config,
  `components.md`.
- `os`: the platform-native theme files, `components.md`.
- `game`: `art-bible.md`, the in-engine primitives, `components.md`.

Next: `/replica-build`.
