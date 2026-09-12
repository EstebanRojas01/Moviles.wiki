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
friends, Google Maps, generic reviews, and physical exploration. The table
below compares those against the four things UniEat does. The differentiation
is the combination, not any single row on its own.

| | Friends / word of mouth | Google Maps | Generic review sites | Walking around campus | **UniEat** |
|---|---|---|---|---|---|
| **Information expires on its own** | No — advice goes stale silently | No — hours and menus persist until edited | No — reviews accumulate indefinitely | Yes, but only at the cost of the walk | **Yes — publications carry an explicit validity window** |
| **Structured, comparable price** | No — informal, often outdated | Partial — `$`–`$$$$` bands only | No — price buried in free text | Yes, if a board is posted | **Yes — numeric price per dish, comparable across the feed** |
| **Structured dietary information** | Depends who you ask | Rarely — occasional tags | No — scattered across review text | Only by asking on site | **Yes — dietary fields on every publication** |
| **Helps recognize an unfamiliar entrance** | Sometimes, verbally | Partial — pin plus Street View, often outdated | No | Yes, by definition | **Yes — storefront photo plus written location reference** |
| **Waiting time before you walk over** | No | No | No | No — only visible on arrival | **Yes — queue estimate with an explicit accuracy indicator** |
| **Reaches unstaffed, small establishments** | Only if someone happens to know them | Listed, but usually without a daily menu | Under-represented — few reviews | Yes | **Yes — posting takes under a minute, one-handed** |

This value proposition is still a design hypothesis. Its impact hasn't
been measured through an actual deployed application.

---

## 2. UI/UX Design

### 2.1 Color Palette

The palette follows a Neo-Flat / Bold Pop direction: solid black borders
instead of soft shadows, and flat, high-contrast color blocks. As in the
original rationale, color mostly carries **state** (fresh, live/active,
confirmed, pending report) rather than decoration, so the feed stays
readable in the few seconds students have between classes (§3.2).

| Swatch | Color | Hex | Usage | Rationale |
|---|---|---|---|---|
| ![#FFDF00](https://placehold.co/15x15/FFDF00/FFDF00.png) | Yellow (primary/brand) | `#FFDF00` | Header, primary CTAs, active nav tab | High contrast under campus daylight; reads as an action, not decoration |
| ![#111111](https://placehold.co/15x15/111111/111111.png) | Black (structural border) | `#111111` | 2.5–3px solid borders on every card and control | Replaces drop shadows with hard contour, so cards stay legible without relying on gradients that wash out outdoors |
| ![#A3E635](https://placehold.co/15x15/A3E635/A3E635.png) | Lime Green | `#A3E635` | "En Campus" tag, "Sigue igual" confirmation (BQ-07) | Reserved only for confirmed-fresh or verified state, never a default neutral, so it doesn't lose meaning |
| ![#00F0FF](https://placehold.co/15x15/00F0FF/00F0FF.png) | Cyan | `#00F0FF` | "¿Indeciso?" banner, active filter selection, accuracy badge | Neutral/informational state — doesn't imply error or confirmation |
| ![#FF5400](https://placehold.co/15x15/FF5400/FF5400.png) | Orange | `#FF5400` | Price, "válido hasta" time labels | Reserved for time-sensitive numeric data only (price, expiry) |
| ![#E5484D](https://placehold.co/15x15/E5484D/E5484D.png) | Coral/Report Red | `#E5484D` | Reserved for future "report outdated" / error states (not yet present in current mockups) | Planned to keep the report/error action visually distinct from the primary yellow CTA, per the fairness commitment in §10.1 |
| ![#FAF8F5](https://placehold.co/15x15/FAF8F5/FAF8F5.png) | Cream background | `#FAF8F5` | App background | Keeps focus on food cards instead of chrome |
| ![#111111](https://placehold.co/15x15/111111/111111.png) | Neutral text | `#111111` / neutral-600 | Dish name / meta text (distance, queue time) | Meets WCAG AA contrast (≥4.5:1) against the cream background, per the accessibility commitment in §10.1 |

**Contrast verification.** Every foreground/background pair used in the UI was
measured against the WCAG 2.1 AA threshold (4.5:1 for normal text, 3:1 for
large text and non-text UI components).

| Foreground | Background | Ratio | AA normal text | Where it appears |
|---|---|---|---|---|
| `#111111` | `#FAF8F5` | 17.8:1 | Pass | Dish name, meta text on feed background |
| `#111111` | `#FFDF00` | 14.2:1 | Pass | Header text, primary CTA labels |
| `#111111` | `#00F0FF` | 13.4:1 | Pass | "¿Indeciso?" banner, active filter chip |
| `#111111` | `#A3E635` | 12.5:1 | Pass | "En Campus" tag, "Sigue igual" confirmation |
| `#111111` | `#E5484D` | 4.8:1 | Pass | Report/error label (black text, not white) |
| `#FFFFFF` | `#E5484D` | 3.9:1 | **Fail** | Not used — reason the report color takes black text |
| `#FF5400` | `#FAF8F5` | 3.0:1 | **Fail** | Price and "válido hasta" labels — see correction below |
| `#111111` | `#FF5400` | 3.1:1 | **Fail** | Price badge fill — see correction below |

**Known contrast issue and planned correction.** The orange currently assigned
to price and expiry labels does not meet AA for normal text in either
direction — as text on the cream background (3.0:1) or as a badge fill with
black text (3.1:1). Price is one of the two most-cited decision criteria
across all three interviews (I1-S3, I3-S1, I6-Q2), so this is decision-critical
text, not chrome, and the 3:1 large-text allowance is not an adequate defence.
The correction is to darken the orange to `#C43D00`, which reaches 4.9:1 as
text on cream and 5.2:1 as a fill with white text while keeping the same hue
role — time-sensitive numeric data only. This is scheduled for MS7 along with
the report-outdated screen.

**Note:** the report/error color above is a planned addition, not yet
implemented in the current Stitch mockups. The "Reportar Cambio" button
currently uses the same neutral white/black styling as other secondary
actions; the dedicated red will be applied in a future iteration (MS7)
once the report-outdated flow gets its own screen.

### 2.2 Typography

- **Typeface:** Space Grotesk, loaded via Google Fonts. Its bold,
  geometric weight matches the Neo-Flat / Bold Pop direction (§2.1) —
  the tall, high-contrast letterforms hold up well against the thick
  black borders and flat color blocks used throughout the UI.
- **Numeral style:** tabular (lining) figures for prices and timestamps,
  so values line up vertically across stacked feed cards. Price is one of
  the two most-cited decision criteria across all three interviews
  (I1-S3, I3-S1, I6-Q2), so this isn't a minor detail.- **Type scale.** Sizes are given in `sp` (scale-independent pixels) rather
  than points, so they respond to the system font-size setting. Line height
  is expressed as an absolute value to keep stacked feed cards on a
  predictable rhythm.

| Role | Size | Weight | Line height | Notes |
|---|---|---|---|---|
| Screen title | 20sp | 700 | 26sp | One per screen |
| Dish / establishment name | 18sp | 700 | 22sp | Uppercase; anchors the card at a glance |
| Price | 16sp | 700 | 20sp | Tabular figures, inside its own bordered badge |
| Body / description | 14sp | 400 | 20sp | Publication detail only |
| Meta text (distance, queue time) | 14sp | 500 | 18sp | |
| Status badges, micro-tags | 12sp | 700 | 16sp | Uppercase, +0.5sp letter-spacing |

- **Minimum size:** 14sp for any text a student reads to decide — dish name,
  establishment name, price, distance, queue time. Badges and micro-tags
  (e.g. "EN CAMPUS", "FILA ~18m") are contextual labels rather than
  decision-critical text and sit at the 12sp accessibility floor.
- **Dynamic type.** The layout is built to reflow rather than truncate when
  the system font scale is increased: feed cards grow vertically and the
  price badge wraps below the name instead of clipping. No text in the feed
  is placed in a fixed-height container.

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
Daily Menu Feed direction selected in MS3. During this MS6 iteration, the
visual direction shifted from an initial Flat/Editorial style (V1) to the
current Neo-Flat / Bold Pop style (V2) — solid black borders, flat
high-contrast colors, no soft shadows — which is the version documented
in §2.1–2.3 above.

- [MS2 prototype (starting point)](https://stitch.withgoogle.com/projects/12917237623612741830) — *Campus Food Explorer*, low-fidelity
- [Current iteration (Daily Menu Feed, V2 Neo-Flat)](https://stitch.withgoogle.com/projects/6680127138406851432) — active prototype for this deliverable

Screens covered so far: home feed, filter/search screen (budget, time
available, dietary restrictions, payment method), publication detail
(with location context, live queue estimate, and accuracy score), and
the "Elige por mí" random-pick screen. Each one traces back to a
functional or quality scenario defined earlier in the wiki.

**Not yet covered — planned for MS7:** establishment posting form,
offline/cached feed state, first-time budget/dietary onboarding, and a
dedicated report-outdated screen (currently a single button on the
detail screen, without its own pending-report state). These are called
out here rather than left undocumented, since the value proposition in
§1 already commits to both the establishment-facing posting flow and the
report-outdated mechanism.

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