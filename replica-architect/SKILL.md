---
name: replica-architect
description: >-
  Plans the architecture for a clone of any software — browser apps, native /
  OS apps, CLI tools, or games — from the recon map replica-recon wrote. For
  browser apps picks a web stack with a database, schema and API. For OS
  apps picks a language, UI framework, persistence and platform APIs. For
  games picks a game engine, scripting language, scene / system layout and
  asset pipeline. UNIX philosophy is its core design contract: small parts
  with clean interfaces, composition, separation of policy from mechanism,
  knowledge in data, and loud failure. Asks the user for their stack before
  assuming anything. Use when the user says "plan the clone", "what stack
  should I use", "design the database", "write the schema", "plan the API",
  "architecture for my version of X", "pick an engine", "pick a UI
  framework", "apply UNIX principles", "make it modular", or after
  /replica-recon finishes.
license: MIT
compatibility: opencode, pi
metadata:
  opencode/slash: "true"
  opencode/autoinvoke: "false"
---

# replica-architect

Reads `replica/recon.md` and `replica/features.csv`. Writes
`replica/architecture.md` (template: architecture.md in this folder).

If there is no recon map, stop and run `/replica-recon` first. Planning a
clone from memory of what an app does is how you miss half of it.

## The core idea: UNIX principles

This skill treats UNIX philosophy as the design contract for the clone, not
as a final checklist. The goal is software that **does one thing well per
part**, **composes cleanly**, and is **simple enough to understand and
change**. It applies to browser apps, OS apps and games alike, in any
language.

Seven of Eric Raymond's 17 principles carry most of the architectural weight:

| principle | the question it answers | where it lands |
| --- | --- | --- |
| **Modularity** | Can each part's job fit in one sentence without "and"? | Stack, API, systems, build order |
| **Composition** | Can parts connect through clean inputs and outputs? | API / system table |
| **Separation** | Where does policy end and mechanism begin? | API, jobs, rules |
| **Simplicity / Parsimony** | What is the smallest thing that does the job? | Stack choices, deferred features |
| **Representation** | Does knowledge live in data and constraints, not branches? | Schema, resources, config |
| **Transparency / Repair** | Is state visible, and do failures announce themselves? | Failure contracts, constraints, jobs |
| **Least Surprise** | Is the common case obvious to the next caller? | Names, routes, permissions |

Ask these as design constraints while you work. Name only the principles that
actually apply to a given decision; do not lecture through all 17.

- Deep reference: `references/unix-principles.md` (all 17 principles, adapted
  to clone architecture, with platform notes).
- Smells and fixes: `references/unix-anti-patterns.md` (God service, policy
  in mechanism, hardcoded sink, silent failure, premature abstraction).

Not dogma. If the original's domain or the chosen platform gives a good reason
to break a principle, write the trade-off into `architecture.md` and move on.

## Platform check

Read `platform:` from `replica/recon.md`. If it is missing, ask the user
once (`browser`, `os`, or `game`) and write it to the file. Every step
below branches on `platform:`.

## Step 1: the stack

Ask the user before picking anything. The shape of the questions depends on
`platform:`. Use your environment's question tool (`AskUserQuestion` in
Claude Code, the prompt tool in opencode and pi).

### browser

1. **Language / framework** — TypeScript, JavaScript, Python, Go, Rust,
   Ruby, PHP, Elixir, or anything else. For each, name a framework that
   fits a small SaaS clone (Next.js, SvelteKit, Remix, Django, FastAPI,
   Rails, Laravel, Phoenix, Axum, etc.).
2. **Database** — Postgres, MySQL, SQLite, MongoDB, or another.
3. **Auth** — managed (Supabase Auth, Clerk, Auth.js, WorkOS), self-hosted
   (NextAuth, Keycloak), or hand-rolled.
4. **Payments** — Stripe, Lemon Squeezy, Paddle, or none yet.
5. **Email** — Resend, Postmark, SES, or none yet.
6. **Jobs / queues** — managed scheduler (Inngest, Trigger.dev, Vercel
   Cron), a worker (BullMQ, Sidekiq, Celery), or none yet.
7. **Files / storage** — Supabase Storage, Cloudflare R2, S3, or none yet.
8. **Hosting** — Vercel, Netlify, Cloudflare Pages, Fly, Render, Railway,
   a VPS, or self-hosted.
9. **Styling** — Tailwind, CSS modules, a UI kit (shadcn/ui, Radix, MUI,
   Chakra), or hand-written CSS.

Defaults table if the user has no preference (managed, documented, cheap at
zero users):

| layer | default | swap for |
| --- | --- | --- |
| web app | Next.js (App Router) + TypeScript | Remix, SvelteKit, Rails |
| styling | Tailwind, tokens from replica-design | CSS modules |
| mobile | Expo (React Native) | SwiftUI, Kotlin |
| database | Postgres on Supabase or Neon | PlanetScale, SQLite (Turso) |
| ORM | Drizzle or Prisma | raw SQL |
| auth | Supabase Auth or Auth.js | Clerk |
| payments | Stripe Checkout + Billing | Lemon Squeezy, Paddle |
| email | Resend or Postmark | SES |
| jobs | Vercel Cron, Inngest or Trigger.dev | a worker on Fly |
| files | Supabase Storage or Cloudflare R2 | S3 |
| hosting | Vercel | Netlify, Fly, Render |

### os

1. **Target platform(s)** — iOS, Android, macOS, Windows, Linux; or cross-
   platform (Flutter, React Native, Kotlin Multiplatform, Tauri, Electron).
2. **Language / UI framework** — Swift + SwiftUI, Kotlin + Jetpack Compose,
   C# + .NET MAUI, Dart + Flutter, C++ + Qt, Rust + Tauri, TypeScript +
   Electron / React Native, or anything else. For CLI tools: Rust, Go,
   Python, Node, Bash, or anything else.
3. **Persistence** — Core Data / SwiftData (Apple), Room (Android),
   SQLite + SQLDelight, Realm, a file format (JSON, SQLite, Protobuf),
   CloudKit / Firebase / Supabase sync, or none.
4. **Auth** — Sign in with Apple / Google, OAuth, magic link, email +
   password, biometric only, or none.
5. **Payments / IAP** — StoreKit 2 (Apple), Google Play Billing, Stripe,
   Paddle, RevenueCat, or none.
6. **Notifications / push** — APNs, FCM, or none.
7. **Distribution** — App Store, Play Store, both, sideload / direct,
   enterprise / MDM.
8. **Hosting backend (if any)** — same as `browser` step 8; or "local-only".

Defaults table if the user has no preference:

| layer | default | swap for |
| --- | --- | --- |
| language | Swift (iOS/macOS) or Kotlin (Android) | Dart, C#, Rust |
| UI | SwiftUI / Jetpack Compose | UIKit, AppKit, XML |
| persistence | SwiftData / Room | Core Data, SQLite, files |
| auth | Sign in with Apple / Google | Auth.js, Clerk, Supabase |
| payments | StoreKit 2 / Play Billing | RevenueCat, Stripe |
| push | APNs / FCM | none |
| distribution | App Store + Play Store | sideload, enterprise |

### game

1. **Engine** — Unity, Unreal Engine, Godot, or a custom engine / framework
   (Bevy, MonoGame, LÖVE, Phaser, Three.js for browser games, etc.).
2. **Scripting language** — C# (Unity), C++ / Blueprints (Unreal),
   GDScript / C# (Godot), Lua, Rust, TypeScript, or engine-native.
3. **Render pipeline** — built-in / URP / HDRP (Unity), forward / deferred
   (Unreal), 2D / 3D (Godot), or custom.
4. **Persistence / save model** — local files, PlayerPrefs-equivalent,
   cloud save (Steam Cloud, PlayFab, GameSparks, custom).
5. **Networking (if any)** — peer-to-peer (Netcode for GameObjects,
   Mirror, Photon Fusion), dedicated server, client-server with matchmaking
   (Steamworks, PlayFab Multiplayer), or none.
6. **Distribution / store** — Steam, Epic Games Store, App Store, Play
   Store, itch.io, GOG, self-hosted, or none yet.
7. **Backend services (if any)** — leaderboards, analytics, crash reporting,
   matchmaking, anti-cheat (Unity Game Services, PlayFab, Steamworks,
   GameAnalytics, Backtrace, or none).

Defaults table if the user has no preference:

| layer | default | swap for |
| --- | --- | --- |
| engine | Godot (free, open, fits a clone) | Unity, Unreal |
| scripting | GDScript or C# | C++, Lua |
| render | engine default | custom |
| persistence | local save files + one cloud slot | none |
| networking | none (single-player first) | Steamworks, PlayFab |
| distribution | itch.io + Steam | Epic, App Store, Play Store |
| services | GameAnalytics + Sentry | PlayFab, Steamworks |

If the user says "you pick", "I don't know", or "whatever's easiest", fall
back to the defaults table for the chosen platform. Otherwise write down
exactly what the user said. One engine. One scripting language. One
distribution target at launch.

Across all platforms: write each choice with one line of why. The clone
does not need the original's architecture, it needs the original's
features.

**Simplicity / Parsimony check.** For every row in the defaults table, ask
what breaks if it is removed. Nothing breaks, cut it. Prefer boring,
well-documented components that do one job and compose over a platform that
owns the whole lifecycle. Defer speculative layers until the vertical slice
proves they are needed.

## Step 2: the schema

Turn the inferred data model into the right shape for the platform.

### browser

Turn it into SQL. For every table:

- `id uuid primary key default gen_random_uuid()`, `created_at`, `updated_at`
- an owner column (`user_id` or `org_id`) on everything a user owns
- foreign keys with an `on delete` rule decided, not defaulted
- indexes on every foreign key and every column you filter or sort by
- enums or check constraints for status fields
- times as `timestamptz`, always, stored in UTC
- money as integer cents plus a currency column
- access rules: Postgres row level security on Supabase, or one
  authorisation check per query in the data layer. Write which.

Example, for a booking app:

```sql
create table bookings (
  id uuid primary key default gen_random_uuid(),
  event_type_id uuid not null references event_types(id) on delete cascade,
  host_id uuid not null references users(id) on delete cascade,
  start_at timestamptz not null,
  end_at timestamptz not null,
  guest_name text not null,
  guest_email text not null,
  guest_timezone text not null,
  status text not null default 'confirmed'
    check (status in ('confirmed','cancelled','rescheduled')),
  answers jsonb not null default '{}',
  created_at timestamptz not null default now(),
  constraint no_zero_length check (end_at > start_at)
);
create index on bookings (host_id, start_at);
```

Then the hard constraints the recon found. Two guests booking the same slot
is a database problem (an exclusion constraint or a unique index), not a UI
problem.

### os

Turn the model into the chosen persistence layer:

- **Core Data / SwiftData (Apple)** — one entity per model, with
  `id` (UUID), `createdAt`, `updatedAt`, an `owner` field where relevant,
  relationships with delete rules, and indexed fields marked as such.
  CloudKit sync if picked: every entity must be CloudKit-compatible (no
  required attributes without defaults).
- **Room (Android)** — one `@Entity` per model, with `id` (UUID or auto),
  `createdAt`, `updatedAt`, foreign keys via `@ForeignKey` with explicit
  `onDelete`, indexed fields via `@Index`.
- **SQLite + SQLDelight (cross-platform)** — one `.sq` file per model with
  the same column rules.
- **Local files (JSON, Protobuf, FlatBuffers)** — list the schemas, the
  on-disk path, the migration story, and the conflict-resolution policy.

For every entity, write the access rules: which user can read / write which
row, and how the app enforces that (SwiftUI/Compose scoping, repository
guards, or a per-query check).

### game

Turn the model into the engine's persistence + runtime layout:

- **Components / structs (Unity DOTS, Unreal structs, Godot resources)**
  for runtime entities — `Player`, `Enemy`, `Weapon`, `Item` — with
  fields and which systems read or write them.
- **Save format** — what gets serialized to disk, where (`%APPDATA%`,
  `Application.persistentDataPath`, `~/.local/share`), the schema
  version field, and the migration policy.
- **Authoritative state** — what lives on the server in multiplayer
  games, and how a client predicts it.

Then the hard constraints the recon found. Two players in the same slot
is a server-side authority problem, not a UI problem.

**Representation check.** Fold knowledge into data: statuses as constrained
values, mappings as tables or config, rules that can be expressed as schema
constraints or declared resources instead of branching code. Name one
authoritative source of truth per fact and say which layer owns it. An
invariant enforced only by a button is not an invariant.

## Step 3: the API

One row per flow from the recon map. The shape of an "API" depends on
`platform:`.

### browser

For every route or server action:

`method path | what it does | who can call it | input | output | flow`

Plus webhooks in (Stripe, calendar providers) and out, and background jobs
(reminders, sync, cleanup) with their schedule.

Only official, public APIs with the user's own keys. Never the original
app's private endpoints, even if they are visible in a browser.

### os

For every platform integration the app uses:

`API / service | what it does | permission required | input | output | flow`

Examples: `StoreKit 2` for IAP, `PhotosUI` for picking images,
`UserNotifications` for reminders, `CoreLocation` for location,
`HealthKit` for health data, `AppIntents` for Shortcuts. Plus any
backend REST endpoints the app calls.

For each, write which permission string is required, why, and the moment
the app asks for it. iOS 17+ apps must justify every permission in the
privacy manifest; write that too.

### game

For every gameplay system / event:

`system / event | what it does | who triggers it | input | output | flow`

Examples: `PlayerController`, `CombatSystem`, `InventorySystem`,
`SaveSystem`, `Matchmaking`, `AchievementService`. Plus any platform
services (Steamworks APIs, Game Center, PlayFab Multiplayer). For each,
note the trigger (input, event, timer) and the state it changes.

**Composition and contract check.** For every row above:

- State the one thing it does in a single sentence with no "and".
- Name its input, output, caller and failure contract (error, remaining
  state, retry safety). A route or system that writes straight to a fixed
  sink cannot be composed; return the value and let the caller decide.
- Keep policy (who may do this, which rule wins, what to notify) in the
  caller or a rule layer; keep mechanism (persist, fetch, charge, send)
  ignorant of business rules.
- Prefer least surprise in names, paths, status codes and permission
  prompts. Ordinary success should be quiet.

## Step 4: the parts that bite

Write a line on each that applies for the chosen platform.

### browser

Time zones and daylight saving, idempotency (webhooks arrive twice), race
conditions, rate limits, file size limits, search, realtime, offline,
email deliverability, multi-tenancy, GDPR deletion.

### os

Permissions and the privacy manifest, background execution limits
(iOS suspends background tasks quickly), battery and thermal throttling,
notifications opt-in, in-app purchase receipt validation, offline-first
sync conflicts, accessibility (VoiceOver / TalkBack labels), store review
guidelines (no private APIs, no misleading metadata), MDM / sideload
constraints for enterprise.

### game

Frame rate and input latency (60 / 120 Hz), save integrity and rollback
on corrupt save, anti-cheat, networking latency and packet loss,
controller / keyboard parity, save migration on engine upgrade, modding
boundaries, store certification (age ratings, content descriptors,
trademark).

Across all platforms, add a **Repair** line for each one that applies: what
error is surfaced, what partial state can remain, and whether a retry is
safe. Fail loudly at boundaries instead of producing a plausible wrong
answer.

## Step 5: build order

The shape of a "vertical slice" depends on `platform:`.

### browser / os

1. **Vertical slice.** The core loop end to end, ugly: sign up, do the
   one thing, see the result. Proves the stack.
2. **Must-haves** from `features.csv`, by area.
3. **Should-haves**, then could-haves.
4. **The fixes** replica-entrepreneur finds, once it has run.

Each milestone lists its screens (S-IDs), tables, routes or platform
APIs.

### game

1. **Vertical slice.** The core loop end to end, ugly: launch, hit
   play, finish one level, see the result. Proves the engine.
2. **Must-haves** from `features.csv`, by area.
3. **Should-haves**, then could-haves.
4. **The fixes** replica-entrepreneur finds, once it has run.

Each milestone lists its scenes / levels (S-IDs), systems, and assets.

**Optimization check.** The vertical slice comes before polish. Order
milestones so each one proves a boundary with the smallest amount of code,
and introduce a shared abstraction only when a second real consumer needs
it. Generate repetitive artefacts (migrations, fixtures, boilerplate) when
you can instead of hand-maintaining parallel lists.

## Output

`replica/architecture.md`, including the **UNIX design check** block from
the template, the schema in the right format for the platform
(`replica/schema.sql` for `browser`; Swift / Kotlin / SQLDelight sources
for `os`; engine-native scripts / resources for `game`), and a summary:
stack in one line, table / entity count, route / API count, the three
riskiest parts, any UNIX principle deliberately broken and why, and the
next step (`/replica-design` for `browser` or `os`; `/replica-design` for
the art style or `/replica-build` directly for `game`).
