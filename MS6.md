## Table of Contents
1. [Value Proposition](#1-value-proposition)
2. [UI/UX Design](#2-uiux-design)
   - 2.1 [Color Palette](#21-color-palette)
   - 2.2 [Typography](#22-typography)
   - 2.3 [Icons and Images](#23-icons-and-images)
   - 2.4 [UI Prototype](#24-ui-prototype)
   - 2.5 [Navigational Patterns](#25-navigational-patterns)

---

## 1. Value Proposition

**For students.** UniEat lets students settle on a food option that fits
their budget, dietary requirements, location, and available time before
they leave the classroom. Right now that information only shows up once
they're already walking. For Alex, that's enough trustworthy information
to actually try an unfamiliar place instead of falling back on the one she
already knows. For Diego, it means choosing on purpose during his fixed
one-hour break, rather than ending up wherever happened to be on the way.

**For establishments.** UniEat gives small, mostly unstaffed food
businesses a channel to reach students who are actively deciding nearby,
plus a way to see whether posting actually produced any interest. That
second part matters: owners who publish every day and get nothing back
have little reason to keep doing it.

**Differentiation from existing alternatives.** Students currently lean on
friends, Google Maps, generic reviews, and physical exploration. None of those sources do all four things UniEat
does: publications that expire on their own instead of quietly going
stale, comparable structured price and dietary fields instead of free
text, location references that help someone recognize an entrance they've
never seen, and a waiting-time estimate a student can check before walking
over. The differentiation is the combination, not any single piece of it
on its own.

This value proposition is still a design hypothesis. Its impact hasn't
been measured through an actual deployed application.

---

## 2. UI/UX Design

### 2.1 Color Palette

The palette starts from one constraint that shows up repeatedly in the
Context Canvas: students only get a few seconds of attention between
classes, so the feed needs to be readable at a glance instead of forcing
anyone to study each card (§3.2). That's why color here mostly carries
state (fresh, expiring, pending report, insufficient information) rather
than decoration.

| Color | Hex | Usage | Rationale |
|---|---|---|---|
| Coral (primary/brand) | `#FF6B4A` | Primary buttons, active filter chips, brand accents | Kept sparse so it still reads as an action, not just another accent color |
| Deep Navy (secondary) | `#1B2A41` | Headers, establishment profile sections, accuracy-score badge | Reads as a "trust" color for information students are relying on to decide (accuracy score, PAS-08; location card, PAS-03) |
| Fresh Green | `#2E9E5B` | "Just posted" tag, "still accurate" confirmation (BQ-07) | Only used for confirmed-fresh information, never as a default neutral state, so it doesn't lose meaning |
| Expiring Amber | `#F5A623` | Publications nearing expiry; "insufficient information" waiting-time or accuracy state (QS-06, QS-08) | Signals "uncertain," not "wrong." Missing evidence isn't a negative rating (§10.1), so this can't read as an error |
| Report Red | `#E5484D` | "Report outdated" action, pending-report notice (QS-01) | Reserved for reporting/error states only, so it never competes with the coral primary action |
| Neutral background | `#F7F7F5` | App background | Keeps the focus on food photos and prices instead of chrome |
| Neutral text (primary/secondary) | `#111827` / `#6B7280` | Dish names / meta text (distance, "posted Xm ago") | Meets WCAG AA contrast (≥4.5:1) against the background, matching the accessibility commitment in §10.1 |

### 2.2 Typography

- **Typeface:** a single humanist/geometric sans-serif available as a
  system font on both platforms (e.g., Inter, or the platform default —
  San Francisco on iOS, Roboto on Android), to avoid licensing overhead and
  keep load times low.
- **Numeral style:** tabular (lining) figures for prices and timestamps,
  so values line up vertically across stacked feed cards. Price is one of
  the two most-cited decision criteria across all three interviews
  (I1-S3, I3-S1, I6-Q2), so this isn't a minor detail.
- **Type scale (feed card, largest to smallest weight/size):** price →
  dish name → establishment name → meta text. That order comes straight
  from what students said they check first (I1-S3, I6-Q2), not from an
  arbitrary sense of visual hierarchy.
- **Minimum size:** 14pt for any body text, no exceptions for
  meta/timestamp text, so the accessibility commitment in §10.1 stays
  enforceable rather than aspirational.

### 2.3 Icons and Images

- **Icon set:** a single outline set on a consistent 24px grid, so icons
  for filters (price, dietary leaf, clock), navigation (feed, map, post,
  profile), and status badges (confirmed check, expiring hourglass,
  offline/cached signal — PAS-09) read as one language instead of a mix of
  styles.
- **Establishment photos are structural, not decorative.** A storefront
  photo directly supports recognizing the entrance (PAS-03, I3-S3), so it
  gets shown at real size on the location card instead of as a thumbnail.
  When there isn't one, the UI shows an explicit "no photo yet" state
  instead of a stock image or blank space, in line with the fairness
  commitment against letting missing data read as poor quality (§10.1).
- **Dish photos stay optional** on the publication form and only appear
  as a small thumbnail in the feed, because the priority on the
  establishment side is a form an owner can finish in under a minute,
  one-handed, mid-shift (§3.2; FS-07).

### 2.4 UI Prototype

The prototype lives in Google Stitch, building on the team's MS2
low-fidelity prototype (*Campus Food Explorer*) and moving it toward the
Daily Menu Feed direction selected in MS3.

- MS2 prototype (starting point): [Stitch project link]
- Current iteration (Daily Menu Feed): [Stitch project link]

Screens covered so far: home feed, publication detail (with location card
and accuracy score), establishment posting form, offline/cached feed
state, budget/dietary onboarding, and the report-outdated flow. Each one
traces back to a functional or quality scenario in §8–§9, so nothing here
is an undocumented design choice.

### 2.5 Navigational Patterns

- **Persistent bottom tab bar:** Feed, Filters/Map, Post (establishment
  accounts only), Profile. It stays flat, no core action is more than one
  tap away, because students only have a few seconds of attention per
  decision (§3.2).
- **Filters live in a pinned chip row** on the feed screen itself: price
  range, dietary tag, "open now." No settings menu to dig through (§3.2;
  QS-05 requires eligible results to update within 2 seconds of a filter
  change).
- **Single-view forms for time-constrained tasks.** Both the
  establishment's daily posting form and the student's budget/dietary
  onboarding are one screen each, no multi-step wizard. That matches the
  "one tap to publish, one hand free" constraint for establishment staff
  and the short-attention constraint for students (§3.2; FS-07).
- **Non-happy-path states get their own real screens.** "No menu
  published today" (QS-02), "Insufficient information" on the
  waiting-time or accuracy card (QS-06, QS-08), and the offline
  cached-feed banner (QS-09) each have a defined visual treatment reachable
  through normal navigation. The app can't let missing data quietly read
  as an absence of options.