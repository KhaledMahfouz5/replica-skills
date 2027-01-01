---
name: replica-launch
description: >-
  Writes the launch for a clone on any platform: a landing page built on
  the positioning angle (browser apps); a store listing for App Store /
  Play Store (OS apps); a Steam / Epic / itch.io store page (games); or
  all of the above for cross-platform clones. Pricing set against the
  original's public pricing and its users' complaints. Listing copy linted
  against store limits and copycat rules. Use when the user says "landing
  page", "pricing", "how much should I charge", "App Store listing",
  "store screenshots", "Steam page", "launch plan", "Product Hunt", or
  after /replica-brand.
license: MIT
compatibility: opencode, pi
metadata:
  opencode/slash: "true"
  opencode/autoinvoke: "false"
---

# replica-launch

Reads `replica/fixes.md` (the angle and the evidence), `replica/brand.md`,
and `replica/brand.json`. Writes `replica/launch/`: `landing.md`,
`pricing.md`, `listing.json`, `launch-plan.md`. The shape of the launch
artefacts depends on `platform:`.

```bash
python3 listing.py replica/launch/listing.json      # limits, claims, the original's name
```

Start from `listing.example.json` in this folder.

## Platform check

Read `platform:` from `replica/recon.md`. Branch every step on it.

## The rules

- **No fake proof.** No invented testimonials, user counts, star ratings,
  press logos or "trusted by" rows. An empty proof section is better than a
  fake one. Real beta users, with permission, are fine.
- **No reviewer quotes as testimonials.** The original's reviews are research.
- **The original's name stays out** of your app name, store listing, keywords
  and ads. Apple and Google reject it, and it invites a takedown.

## Step 1: landing page

### browser

`landing.md`, section by section, then build it in the project:

1. **Hero**: the angle as a headline (what you do, for whom), one line under
   it, one button. Screenshot of the real product.
2. **The problem**: the top two "hate" themes, in plain words. Paraphrase,
   do not quote reviewers.
3. **How it works**: three steps, from the core flow.
4. **Features**: each tied to a fix from `fixes.md`. Lead with the fixes,
   not the parity features. Parity is the price of entry.
5. **Pricing**: the table from step 2.
6. **FAQ**: the real objections, including "can I import from {{category}}
   tools?" if you built an importer.
7. **Final call to action.**

Copy in the brand voice. Run replica-design's contrast check on the page.

### os

A landing page is still useful (people search the web before they
download). Make it brief: hero, two-minute video, three fix-themed
features, download links to App Store and Play Store, a privacy-policy
link. Then the App Store / Play Store listing (Step 3) is the real
launch artefact.

### game

A landing page on the studio's site (or the Steam page itself acts as
one) with the hook, the trailer, the screenshots, the system
requirements, and the buy button. For Steam, the Steam page is the
landing page; for itch.io, the project page is the landing page.

## Step 2: pricing

`pricing.md`:

- The original's public pricing page and 2 or 3 alternatives, in one table,
  with the URL and the date read. Prices change, so the date matters.
- What reviewers said about price and billing, from `feedback.md`, with counts.
- The model: free plan or trial, per seat or flat, monthly and annual
  (annual usually 2 months free).
- Three tiers at most. Name them by who they are for.
- Fix the billing complaints in the product: one-click cancel, clear renewal
  emails, no surprise per-seat jumps.

Platform-specific:

- **browser**: the Stripe products and prices to create (the user creates
  them).
- **os**: App Store and Play Store price tiers (the user picks); IAP
  consumables vs. non-consumables vs. subscriptions; Family Sharing
  considered for iOS. One-tap restore purchases.
- **game**: Steam regional pricing tiers, free-to-play with IAP / DLC /
  season pass, or one-time purchase with optional DLC. Refund policy
  respected.

## Step 3: store listing

The store listing is the right artefact for `os` and `game`; for `browser`
it is still useful as a "you can install from the store" annex if you ship a
mobile wrapper.

### os

Fill `listing.json`, then:

```bash
python3 listing.py replica/launch/listing.json
```

It checks App Store limits (name 30, subtitle 30, promotional text 170,
keywords 100, description 4000) and Google Play's (title 30, short
description 80, full 4000), counts characters the way a person does, flags
ranking and price claims in short fields, emoji, wasted keyword characters,
and **any name from `avoid`** anywhere in the listing. Exit 1 on an error.

Apple's App Review Guideline 4.1 (Copycats) rejects apps that simply copy a
popular app or make minor changes to another app's name or UI. Your fixes
and your own brand are what get you through review, so make them visible in
the screenshots and the first lines of the description.

Also prepare: screenshots at the current required sizes (check App Store
Connect and Play Console when you upload, they change), privacy labels and
the data safety form, privacy policy and support URLs, age rating, and review
notes with a demo account the reviewer can use.

### game

`store-page.md` for the chosen store(s):

- **Steam** — store-page name, capsule (the 616x353 header), header
  capsule (460x215), main capsule (616x353), small capsule (246x144),
  screenshots (at least 5), trailer (mp4, 30s ideal, no copyrighted
  audio), short description (limit 300 chars on Steam), about-the-game
  (no limit but write for the fold), system requirements (Windows / macOS
  / Linux as supported), age rating (via IARC if selling on Steam), tags
  (the user picks from Steam's curated list). `listing.py` can lint the
  short description and the name.
- **Epic Games Store** — name, images (thumbnail + product image +
  offer image), about-the-game, system requirements, age rating.
- **itch.io** — title, short text, full text, cover image (630x315),
  thumbnail (same), screenshots, downloadable file(s), tags.
- **App Store / Play Store** — same as `os` above, plus a game-specific
  age rating via the store's IARC questionnaire.

Apple's and Google's copycat rules apply to mobile games too. Steam has no
formal copycat rule but a derivative clone with no clear angle does not
sell.

## Step 4: launch plan

`launch-plan.md`: a waitlist or beta list before launch, analytics and error
tracking live, where the original's unhappy users talk (the Reddit threads
and communities from the research), a Product Hunt or Hacker News post that
leads with the fix, and the first 10 users to talk to by hand.

Platform-specific additions:

- **os**: a TestFlight / Play internal-testing build first, then beta via
  TestFlight external testing or Play open / closed testing, then
  production. Coordinate the listing update with the production
  submission.
- **game**: a Steam Playtest or a public demo first, then the production
  release. Schedule the store-page update to go live at launch. For
  multiplayer, a stress-test weekend before launch.

## Output

`replica/launch/` complete, the landing page built, `listing.py` passing,
store-page draft written. Next: `/replica-deploy`.
