---
name: replica-architect
description: >-
  Plans the stack, database schema and API for an app clone, from the recon
  map replica-recon wrote. Picks boring, managed tech, turns the inferred data
  model into real SQL with indexes and access rules, lists every route by
  flow, and orders the build as a thin vertical slice first. Use when the user
  says "plan the clone", "what stack should I use", "design the database",
  "write the schema", "plan the API", "architecture for my version of X", or
  after /replica-recon finishes.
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

## Step 1: the stack

Ask the user before choosing anything. The user may already know their stack,
or they may want a recommendation. Use your environment's question tool
(`AskUserQuestion` in Claude Code, the prompt tool in opencode and pi) to ask
in one round:

1. **Language / framework** — TypeScript, JavaScript, Python, Go, Rust, Ruby,
   PHP, Elixir, or anything else. For each, name a framework that fits a
   small SaaS clone (Next.js, SvelteKit, Remix, Django, FastAPI, Rails,
   Laravel, Phoenix, Axum, etc.).
2. **Database** — Postgres, MySQL, SQLite, MongoDB, or another.
3. **Auth** — managed (Supabase Auth, Clerk, Auth.js, WorkOS), self-hosted
   (NextAuth, Keycloak), or hand-rolled.
4. **Payments** — Stripe, Lemon Squeezy, Paddle, or none yet.
5. **Email** — Resend, Postmark, SES, or none yet.
6. **Jobs / queues** — a managed scheduler (Inngest, Trigger.dev, Vercel
   Cron), a worker (BullMQ, Sidekiq, Celery), or none yet.
7. **Files / storage** — Supabase Storage, Cloudflare R2, S3, or none yet.
8. **Hosting** — Vercel, Netlify, Cloudflare Pages, Fly, Render, Railway,
   a VPS, or self-hosted.
9. **Styling** — Tailwind, CSS modules, a UI kit (shadcn/ui, Radix, MUI,
   Chakra), or hand-written CSS.

If the user says "you pick", "I don't know", or "whatever's easiest", fall
back to the defaults below — managed, documented and cheap at zero users.
Otherwise write down exactly what the user said and use those choices.

| layer | default (only if user has no preference) | swap for |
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

Write each choice with one line of why. One database. No microservices. The
clone does not need the original's architecture, it needs the original's
features.

## Step 2: the schema

Turn the inferred data model into SQL. For every table:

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

## Step 3: the API

One table per flow from the recon map. For every route or server action:

`method path | what it does | who can call it | input | output | flow`

Plus webhooks in (Stripe, calendar providers) and out, and background jobs
(reminders, sync, cleanup) with their schedule.

Only official, public APIs with the user's own keys. Never the original app's
private endpoints, even if they are visible in a browser.

## Step 4: the parts that bite

Write a line on each that applies: time zones and daylight saving, idempotency
(webhooks arrive twice), race conditions, rate limits, file size limits,
search, realtime, offline, email deliverability, multi-tenancy, GDPR deletion.

## Step 5: build order

1. **Vertical slice.** The core loop end to end, ugly: sign up, do the one
   thing, see the result. Proves the stack.
2. **Must-haves** from `features.csv`, by area.
3. **Should-haves**, then could-haves.
4. **The fixes** replica-entrepreneur finds, once it has run.

Each milestone lists its screens (S-IDs), tables and routes.

## Output

`replica/architecture.md`, the SQL in `replica/schema.sql` or as the first
migration, and a summary: stack in one line, table count, route count, the
three riskiest parts, and the next step: `/replica-design`.
