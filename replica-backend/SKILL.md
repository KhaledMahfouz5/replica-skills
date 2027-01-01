---
name: replica-backend
description: >-
  Builds the data, auth and integrations layer for a clone. For browser
  apps: auth, database migrations and access rules, payments with Stripe,
  email, background jobs and third-party integrations. For native / OS apps:
  local persistence wired to the data layer, on-device auth (Sign in with
  Apple / Google), in-app purchase (StoreKit 2 / Play Billing), push
  notifications, and any backend API the app calls. For games: local save
  system, cloud save (Steam Cloud / PlayFab), leaderboards, achievements,
  and any platform service (Steamworks, Game Center, Google Play Games).
  Always uses official, public APIs only, with the user's own keys. Use
  when the user says "add login", "set up auth", "wire up the database",
  "add payments", "connect Stripe", "add IAP", "send push notifications",
  "add Google Calendar", "send emails", "wire up cloud save", "backend for
  my clone", or when /replica-build is running on fake data.
license: MIT
compatibility: opencode, pi
metadata:
  opencode/slash: "true"
  opencode/autoinvoke: "false"
---

# replica-backend

Reads `replica/architecture.md`. Writes migrations, persistence, server or
platform-side code, and keeps `replica/backend.md` (checklist below) up to
date.

## Platform check

Read `platform:` from `replica/recon.md`. Branch every step on it. The
shape of a "backend" varies: `browser` is server-side (database, API, jobs);
`os` is on-device persistence plus platform APIs and an optional backend;
`game` is local save plus optional game services (cloud save, leaderboards,
multiplayer).

## The rules

- **Official, public APIs only, with the user's own keys.** Never call the
  original app's private endpoints, never reuse its OAuth client, never proxy
  through it.
- **The user creates accounts and keys.** Claude never signs up for services,
  never types a password, card or live key. The user creates the Stripe,
  Supabase, Resend or Google Cloud project and puts keys in `.env.local`.
  Claude writes `.env.example` with every variable name and no values.
- **Test mode first.** Stripe test keys and test cards until replica-deploy.

## Auth

### browser

- Email sign up with verification, password reset, magic link if the original
  has it. OAuth (Google, Apple) with the user's own developer apps.
- Sessions: http-only secure cookies. Sign out everywhere.
- Roles and teams if the recon map has them: owner, admin, member, with one
  function that answers "can this user do this to this record".
- Account deletion that actually deletes. Apple requires it for apps with
  sign up.

### os

- Sign in with Apple (required on iOS if any other social login is offered;
  skip if the app has no account concept at all). Optional Google, email +
  password, magic link, biometric-only.
- Tokens stored in the Keychain (iOS) or EncryptedSharedPreferences /
  Keystore (Android). Never `UserDefaults` for tokens.
- Roles and teams if the recon map has them, with one function that answers
  "can this user do this to this record". Tested with a second user.
- Account deletion that actually deletes both the on-device record and any
  server-side data. iOS requires it for apps with sign up; the App Store
  review checklist includes a flow that proves the deletion works.
- If the app has a backend (the architecture said so), wire the same
  auth + RLS / authorisation rules as the `browser` branch.

### game

- Sign-in is usually optional and tied to a platform identity (Steam,
  Game Center, Google Play Games) or a custom account.
- If the game has any cloud save, leaderboard or multiplayer, the auth
  token must be validated server-side; never trust a client-asserted
  identity.

## Database

### browser

- Migrations from `architecture.md`, checked in, run by a script.
- Access rules on every table: row level security policies on Supabase, or
  the authorisation function called in every query. Test it: a second user
  must get nothing back.
- Seed script with realistic fake data (no real people).
- Backups on (the host's daily backups count, check they are enabled).

### os

- The on-device persistence from `architecture.md` (Core Data / SwiftData,
  Room, SQLite + SQLDelight, Realm, files).
- Migrations checked in. For Core Data: lightweight + on-demand migrations
  with a mapping model; for Room: auto-migrations or explicit `Migration`
  classes; for raw SQLite: a versioned migration table.
- Repository interfaces that screens depend on, with an in-memory fake for
  tests and previews.
- If the architecture picked a sync backend (CloudKit, Firebase, Supabase,
  custom REST), wire it here, with conflict-resolution policy from
  `architecture.md` Step 4.
- Backups: iOS/iCloud and Android auto-backup are user-controlled. Document
  the behaviour; do not silently back up sensitive data (auth tokens,
  unreleased purchases).

### game

- The local save system from `architecture.md`: schema-versioned files in
  the engine's persistent path, written atomically (write-temp + rename),
  with a corruption-recovery policy (one backup slot, fall back to it).
- If the architecture picked cloud save, the cloud provider's API (Steam
  Cloud, PlayFab, custom), with conflict resolution (last-write-wins vs.
  server-authoritative per field).
- Anti-cheat only at the server boundary; client save files are
  untrusted. Validate cloud-stored data on the server before awarding
  achievements or ranks.

## Payments

### browser

- Stripe Checkout for sign up to a plan, the Customer Portal for changes and
  cancelling. Do not build card forms.
- Webhooks: verify the signature, store the event id, make every handler
  idempotent (Stripe retries). Handle `checkout.session.completed`,
  `customer.subscription.updated`, `customer.subscription.deleted`,
  `invoice.payment_failed`.
- Subscription status lives in your database, updated by webhooks, read by
  your app. Never trust the client.
- Cancelling is one click. Hard-to-cancel billing is a top complaint about
  most apps, and in many places it is illegal.

### os

- **iOS** — StoreKit 2 (`Product`, `Transaction`, `Entitlement`). Receipts
  are now signed JWS, validated by App Store Server Notifications or the
  App Store Server API. Handle `didChangeRenewalStatus`,
  `didFailToRenew`, `refunded`, `revoked`. Never trust the client. One-
  click restore purchases. Family Sharing considered.
- **Android** — Google Play Billing v6+ (`BillingClient`, `ProductDetails`,
  `Purchase`). Acknowledge purchases within 3 days or they refund.
  One-click restore.
- **Cross-platform** — RevenueCat if you want one SDK across both (and
  optional Stripe for web purchases).
- Server-side entitlement record updated by the platform's server
  notifications, never by the client.
- Cancelling is one tap. Hard-to-cancel IAP is a top review complaint.

### game

- If the game sells IAP, treat it as `os` above (same StoreKit 2 / Play
  Billing logic).
- If the game sells via Steam, use Steam Microtransactions (the Steamworks
  SDK + a backend that validates the entitlement).
- If the architecture picked no payments, skip this section.

## Email and jobs

### browser

- Transactional email through Resend or Postmark from your own domain.
  Templates written fresh.
- Jobs for anything time-based (reminders, digests, sync, cleanup) with
  retries and a dead-letter log. Times in UTC, shown in the user's zone.

### os

- Push notifications through APNs (iOS) and FCM (Android). Tokens
  registered with the user's consent; refreshed on app launch.
- Background processing: iOS `BGTaskScheduler` for deferrable work
  (sync, cleanup); Android `WorkManager` for the same. Respect platform
  limits (iOS suspends aggressively; Android battery saver matters).
- Transactional email only if the architecture picked a backend.

### game

- Push notifications only if multiplayer or live-ops; otherwise skip.
- Background jobs: Steamworks callbacks for workshop / DLC, PlayFab
  scheduled tasks, or your own backend scheduler.

## Integrations

For each integration in the feature matrix: the official API, the OAuth
scopes needed (fewest possible), the provider's review process, rate limits.
Google scopes like Calendar need Google's OAuth verification before public
launch, which takes weeks. Start it early and write that in `backend.md`.

`os` apps that need calendar / contacts / photos / location declare those
in the privacy manifest (`NSPrivacyAccessedAPIType` reasons on iOS,
`@Permission` annotations on Android) and request at the moment of use,
not at first launch.

## Security checklist

### browser

- [ ] secrets only in env vars, `.env*` in `.gitignore`, nothing in client bundles
- [ ] input validated on the server (zod or similar) on every route
- [ ] authorisation checked on every read and write, tested with a second user
- [ ] rate limits on auth, sign up, and anything that sends email or SMS
- [ ] webhooks verify signatures
- [ ] uploads: size and type limits, served from a separate domain or bucket
- [ ] no user data in URLs or logs
- [ ] dependencies audited (`npm audit`)
- [ ] privacy policy lists every processor (Stripe, Resend, host, analytics)

### os

- [ ] secrets only in Keychain (iOS) / Keystore (Android), never `UserDefaults` / `SharedPreferences`
- [ ] transport security: ATS on iOS on by default; cleartext traffic off on Android
- [ ] input validated at the boundary (decoding JSON, parsing input)
- [ ] authorisation checked at the boundary (repository guards) and tested with a second user
- [ ] rate limits on auth, sign up, and any backend call
- [ ] uploads: size and type limits, served from a separate bucket
- [ ] privacy manifest accurate (`NSPrivacyAccessedAPIType`, Android permissions)
- [ ] permissions requested at the moment of use, with a one-line rationale
- [ ] dependencies audited
- [ ] privacy policy lists every processor

### game

- [ ] save files written atomically (write-temp + rename), with a backup slot
- [ ] cloud-stored data validated on the server before awarding achievements / ranks
- [ ] tokens validated server-side; never trust a client-asserted identity
- [ ] dependencies audited
- [ ] privacy policy lists every processor (Steam, PlayFab, analytics, crash)

## Output

Working auth, persistence, payments in test mode (or store sandbox for
`os`), email / push as applicable, and the integrations, `.env.example`,
`replica/backend.md` with the checklist ticked, feature matrix rows
updated. Next: `/replica-test`.
