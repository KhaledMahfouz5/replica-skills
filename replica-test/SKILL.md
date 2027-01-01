---
name: replica-test
description: >-
  Tests a clone for bugs across every platform. For browser apps: Playwright
  end-to-end tests plus manual click-through. For native / OS apps:
  XCUITest (iOS), Espresso / Compose UI tests (Android), Detox / Maestro
  (cross-platform), plus on-device QA. For games: engine-native test
  framework (Unity Test Framework, Automation Framework, GUT), plus
  manual gameplay QA and frame-rate checks. Generates a test plan from
  the recon flows, reports bugs in a fixed format with severity, steps and
  evidence. Use when the user says "test my clone", "find bugs", "QA
  this", "click through everything", "write e2e tests", "does it work",
  or after /replica-build or /replica-backend.
license: MIT
compatibility: opencode, pi
metadata:
  opencode/slash: "true"
  opencode/autoinvoke: "false"
---

# replica-test

Reads the flows in `replica/recon.md`. Writes `replica/test-plan.md`,
`replica/bugs.md`, and platform-appropriate tests. Templates in this
folder: `test-plan.md`, `bug-report.md`, `e2e.example.spec.ts`.

## Platform check

Read `platform:` from `replica/recon.md`. The test framework and the
device matrix change per platform. Branch every step on it.

## The rule

**Test your clone, not the original.** Never load test, fuzz, script or
hammer the original app's servers. Using the original by hand, as a normal
user, to see how it behaves is fine.

## Step 1: the plan

For every flow F01, F02... in the recon map, write:

- **Happy path**: the steps, and what the user should see at the end.
- **Edge cases** that apply. The base list:
  empty input, very long input, emoji and accents, two instances at once,
  double tap on submit, back button mid-flow, refresh mid-flow, slow
  network, offline, expired session, second user's data (must be invisible),
  time zones and daylight saving, narrow width, keyboard only, screen reader
  labels.
- **Negative cases**: wrong password, payment declined (Stripe test card
  `4000 0000 0000 0002` for `browser`; a sandbox card decline for `os`),
  permission denied, deleted record.

Number every case: F01-H1, F01-E3, F01-N2.

Platform-specific additions:

- **browser**: two tabs at once (race), pop-ups blocked.
- **os**: low-memory warning, backgrounding mid-flow, permission
  denied at runtime, screen rotation (if supported), Dynamic Type at the
  largest size, dark mode, VoiceOver / TalkBack through the flow.
- **game**: pause mid-action, save during a cutscene, controller
  disconnect mid-fight, frame rate at the minimum-spec device,
  audio-only checks (no music on the wrong scene).

## Step 2: automate what you can

The framework and tooling depend on `platform:`.

### browser

Playwright, one spec per flow, against the local dev server with seed data.
Use roles and labels for selectors (`getByRole('button', { name: 'Book' })`),
never CSS classes. See `e2e.example.spec.ts`.

```bash
npm i -D @playwright/test && npx playwright install chromium
npx playwright test
```

Add to every spec: fail on console errors, fail on any 5xx response, and an
axe accessibility scan (`@axe-core/playwright`) on each screen.

### os

- **iOS / macOS** — XCUITest. One spec per flow, against the local build
  with seed data. Use accessibility identifiers (`accessibilityIdentifier`)
  and accessibility labels for selectors. Run on the simulator matrix
  (the smallest and the largest screen the architecture picked).
- **Android** — Espresso (View) or Compose UI tests. One spec per flow.
  Use `contentDescription` and `testTag` for selectors.
- **Cross-platform (React Native / Flutter / KMP)** — Detox or Maestro.
  Pick one and document it.

Add to every spec: fail on accessibility violations (`XCUITest`'s audit,
Espresso's `AccessibilityChecks`), fail on any uncaught exception in the
log, and a smoke pass for low-memory and backgrounding.

### game

- **Unity** — Unity Test Framework (EditMode + PlayMode tests). One
  PlayMode test per scene flow.
- **Unreal** — Automation Framework + Functional Tests.
- **Godot** — GUT (Godot Unit Test) or built-in `GdUnit4`.

Add to every test: a frame-rate budget assertion on the minimum-spec
target device, and a save-round-trip test that writes, reloads, and
verifies the state.

## Step 3: click through the rest

What cannot be automated (real emails arriving, OAuth with real providers,
payments end to end, visual glitches) gets a manual pass. If a device /
browser tool is available, drive the local clone with it and screenshot
each step. Otherwise give the user the checklist and wait for answers.

For `game`, the manual pass is the most important part: an hour of actual
gameplay per major flow, looking for feel issues that tests do not catch
(input lag, camera pop, audio mix, difficulty spikes).

## Step 4: report bugs

Every bug goes in `replica/bugs.md` in the `bug-report.md` format: an ID, a
severity, exact steps, expected, actual, evidence. Severity:

| | means |
| --- | --- |
| S1 | data loss, security hole, payments wrong, core flow blocked, save corruption |
| S2 | a feature broken, no workaround |
| S3 | broken with a workaround, or visibly wrong |
| S4 | cosmetic |

Only report what you reproduced. "Might be an issue" goes in a separate
"to check" list. For `game`, add a fifth severity tier:

| | means |
| --- | --- |
| G | game-feel bug: input lag, frame drop, audio mix, camera pop. Always at least S3. |

## Step 5: fix loop

Fix S1 and S2 first. For every fix: write the failing test first, fix, watch
it pass, keep the test. Re-run the whole suite after each batch. Update
`bugs.md` with the commit that fixed each one.

## Output

`test-plan.md`, the specs, `bugs.md`, and a summary: cases run, passed,
failed, bugs by severity, fixed so far. Ship nothing with an open S1 (or
G-tier game-feel bug that breaks the core loop). Next: `/replica-diff`.
