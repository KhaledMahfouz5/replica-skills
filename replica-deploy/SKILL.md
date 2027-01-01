---
name: replica-deploy
description: >-
  Ships a clone live. For browser apps: a preflight gate (tests green,
  parity must-haves done, rebrand sweep clean, legal pages up), production
  database and env vars, the host, DNS for the domain and for email,
  monitoring. For native / OS apps: App Store / Play Store submission
  with the right listing, privacy manifest, code signing, TestFlight
  internal testing and Play internal track, plus production backend if
  any. For games: Steam / Epic / itch.io / App Store / Play Store
  submission with age ratings, content descriptors, store page assets,
  and any backend service live. Asks before going live, never buys a
  domain, enters a card, or types a live key. Use when the user says
  "deploy it", "ship it", "put it live", "connect my domain", "go to
  production", "publish the app", "submit to the App Store", "publish on
  Steam", or after /replica-launch.
license: MIT
compatibility: opencode, pi
metadata:
  opencode/slash: "true"
  opencode/autoinvoke: "false"
---

# replica-deploy

Reads everything in `replica/`. Writes `replica/deploy.md` (the checklist in
`preflight.md` in this folder, filled in).

## Platform check

Read `platform:` from `replica/recon.md`. The "going live" surface is
completely different per platform: `browser` is hosting + DNS; `os` is App
Store / Play Store submission; `game` is Steam / Epic / App Store / Play
Store submission with age ratings and store-page assets.

## The rules

- **Nothing goes live without the user's go.** Show the preflight results and
  ask.
- **The user buys and signs in.** Claude never buys a domain, enters a card,
  types a password or pastes a live key. Claude writes the exact DNS records,
  env var names and commands; the user does the account steps.
- **Not until it is rebranded.** The sweep must be clean. No exceptions.

## Step 1: preflight

Run every applicable check and paste the results into `deploy.md`.

### browser

```bash
npx playwright test                                                  # replica-test
python3 ../replica-diff/parity.py replica/features.csv               # must-haves done
python3 ../replica-brand/sweep.py . --config replica/brand.json      # exit 0: clean
npm run build                                                        # production build passes
```

Plus by hand: no open S1 or S2 bugs, privacy policy and terms pages live
(listing every processor), cookie banner if you use non-essential cookies in
the EU or UK, account deletion works, the favicon, titles and OG image are
yours.

### os

```bash
# Swift / Xcode
swift build -c release && xcodebuild -scheme App -configuration Release -destination 'generic/platform=iOS' build
# Gradle / Android
./gradlew assembleRelease
# Cross-platform
flutter build apk --release && flutter build ios --release
# Detox / Maestro
detox build --configuration release && detox test --configuration release
```

Plus by hand: privacy manifest accurate, all permission strings justified
and used, no open S1 or S2 bugs, App Store / Play Store listing linted
(replica-launch ran), account deletion works, age rating questionnaire
complete, code signing identities set up by the user.

### game

```bash
# Unity
unity -batchmode -quit -projectPath . -buildTarget StandaloneWindows64 -executeMethod BuildScript.BuildRelease
# Unreal
UnrealEditor-Cmd.exe <project> -run=Cook -targetplatform=Windows -unattended
# Godot
godot --headless --export-release "Linux" build/game.x86_64
```

Plus by hand: no open S1 or S2 bugs, save integrity tested, no engine
errors in the release build, all store-page assets present, age rating
questionnaire complete, store-page draft reviewed.

(Paths are relative to wherever the pack is installed. Under
`~/.claude/skills/` that is `~/.claude/skills/replica-diff/parity.py`, under
`~/.config/opencode/skills/` that is `~/.config/opencode/skills/replica-diff/parity.py`,
and so on. Project-local installs put the same folders next to your repo.)

Any failure stops the deploy. Say which and why.

## Step 2: production services

### browser

- A **separate production project** for the database (never the dev one),
  backups on, migrations run by the deploy, not by hand.
- Env vars set in the host for production, matching `.env.example`. Live
  keys only here.
- **Stripe**: switch to live mode, recreate products and prices, add the
  production webhook endpoint and its signing secret, test one real
  purchase and refund it.
- **OAuth**: add the production domain to every provider's redirect URIs and
  authorised origins. Google scopes that need verification must be approved,
  or only test users can sign in.
- **Email**: the sending domain verified with the provider.

### os

- **App Store Connect** — the user creates the app record, fills the
  bundle id, sets the SKU, and adds the signing identities. Claude writes
  the values; the user types them.
- **App Store Server API** key — if the app uses IAP, the user creates the
  key in App Store Connect and pastes it; Claude wires the backend.
- **Play Console** — the user creates the app, the service account JSON
  for Play Developer API, and links the API to the backend. For Play
  Billing, the user activates the product list and adds the testers.
- **Push (APNs)** — the user creates the APNs auth key, uploads it to the
  backend, and registers the production bundle id.
- **Push (FCM)** — the user creates the Firebase project, downloads
  `google-services.json` (Android) and `GoogleService-Info.plist` (iOS),
  pastes them in.
- **Backend (if any)** — same as `browser`: separate production project,
  env vars, OAuth redirect URIs.

### game

- **Steamworks** — the user registers the app on Steamworks, gets the
  AppID, the publisher key, and the depot configs. Claude writes the
  Steamworks SDK calls; the user does the account steps.
- **Epic Games Store** — the user creates the offer, the sandbox, the
  release; Claude writes the launcher config.
- **itch.io** — the user creates the project page; Claude writes the
  butler push commands.
- **Cloud saves** — Steam Cloud, PlayFab, or custom. Wired in
  `replica-backend`.
- **Backend services (PlayFab / GameSparks / custom)** — same as
  `browser`: separate production project, env vars.

## Step 3: host, store, and domain

### browser

Ask the user where they want to host. Read the choice from
`replica/architecture.md` (set in `/replica-architect`). If the user has no
preference, suggest Vercel for Next.js, Netlify / Cloudflare Pages for static
or edge, Fly or Render for long-running services, and a VPS (Hetzner, DigitalOcean)
for self-managed — and let them choose. Connect the repo so `main` deploys
and pull requests get preview URLs.

The domain, after the user buys it at any registrar:

| record | name | value |
| --- | --- | --- |
| A | @ | the host's apex IP (Vercel: shown in the domain settings) |
| CNAME | www | the host's target (Vercel: `cname.vercel-dns.com`) |
| TXT | @ or a subdomain | the host's verification value, if asked |

Email DNS from the email provider: SPF (TXT), DKIM (CNAME or TXT), and a
DMARC record starting at `v=DMARC1; p=none; rua=mailto:you@yourdomain` then
tightened to `quarantine` once reports are clean. Without these, your
confirmation emails go to spam.

Pick one canonical host (apex or www) and redirect the other. HTTPS is
automatic on the hosts above; check it.

### os

The "host" is the App Store (iOS) and / or Play Store (Android). Claude
writes the metadata; the user submits.

- **App Store** — `eas submit` (Expo) or Xcode Archive + App Store Connect
  upload (native). Internal testing via TestFlight first; the user adds
  internal testers in App Store Connect. Then the production submission,
  with the listing from `replica-launch`.
- **Play Store** — `eas submit` (Expo) or `bundletool` / Play Console
  upload (native). Internal track first, then production.
- **Code signing** — distribution certificate + provisioning profile
  (iOS), upload key + key store (Android). The user owns these; Claude
  never sees the private keys.

### game

The "host" is the store(s) the architecture picked.

- **Steam** — Steamworks SDK build + Steam Pipe upload to the user's
  depot. Internal beta first (a Steam Playtest or a separate beta depot),
  then the production release. AppID and publisher key from the user's
  Steamworks account.
- **Epic Games Store** — same pattern, via the Epic launcher config.
- **itch.io** — `butler push` from CI.
- **App Store / Play Store** — as in `os` above, with a game-specific
  age-rating questionnaire (IARC for mobile, PEGI / ESRB for Steam).
- **Launcher** (if self-hosted) — a download endpoint + a checksummed
  installer; the user owns the CDN or hosting.

## Step 4: watch it

### browser

Error tracking (Sentry or the host's), uptime checks on the home page and the
core flow's API, logs kept, analytics (a privacy-friendly one avoids the
cookie banner), and an alert to the user's email or phone. Then do the core
flow on the live site yourself, and ask the user to do it on their phone.

### os

Crash reporting (Crashlytics / Sentry / the platform's own), store
review monitoring (respond within the App Store / Play Console
review-response window), analytics (privacy-friendly, ATT prompt if
tracking), push-delivery metrics, App Store / Play Console sales and
downloads reports. Then ask the user to use the app on their phone for a
day and report anything that feels off.

### game

Crash reporting (Backtrace, Sentry, the platform's own), store-review
monitoring (Steam, App Store, Play Store), player analytics
(GameAnalytics, Unity Analytics, custom), server-status page if the game
has multiplayer, refund-rate monitoring, and a watch on the minimum-spec
device for frame-rate regressions after a content update.

## Step 5: post-launch

For every platform, watch the first week:

- the must-haves in the recon map all still pass
- no new S1 / S2 bugs
- signup-to-first-value still works
- the brand sweep still clean (no leftover original assets after a
  rushed hotfix)
- store / host / DNS still healthy

Schedule the post-mortem and the first iteration from `replica-entrepreneur`'s
fix list.

## Output

`replica/deploy.md` with every check and its result, the live URL or store
URL, the DNS / store / push records set, and what to watch in the first
week. The clone is now an app with your name on it.
