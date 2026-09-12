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


### 2.2 Typography

- **Typeface:** Space Grotesk, loaded via Google Fonts and applied
  globally across the current V2 mockup. The earlier V1 direction used Plus Jakarta Sans instead; the V2 export's `<head>` still
  imports Plus Jakarta Sans as a leftover from copying the V1 file, but
  no element in the current screens actually renders in it, so it can be
  dropped in the next export. Space Grotesk's bold, geometric weight
  matches the Neo-Flat / Bold Pop direction — the tall,
  high-contrast letterforms hold up well against the thick black borders
  and flat color blocks used throughout the UI.
- **Numeral style:** tabular figures for prices and timestamps,
  so values line up vertically across stacked feed cards. Price is one of
  the two most-cited decision criteria across all three interviews, so this isn't a minor detail.
- **Type scale.** Sizes are given in `sp` (scale-independent pixels) rather
  than points, so they respond to the system font-size setting. Line height
  is expressed as an absolute value to keep stacked feed cards on a
  predictable rhythm.

| Role | Size | Weight | Line height | Notes |
|---|---|---|---|---|
| Screen title | 20sp | 700 | 26sp | One per screen |
| Dish / establishment name | 18sp | 700 | 22sp | Uppercase; anchors the card at a glance — confirmed in the current Stitch export |
| Price | 16sp | 700 | 20sp | Tabular figures, inside its own bordered badge — confirmed in the current Stitch export |
| Body / description | 14sp | 400 | 20sp | Publication detail only |
| Meta text (distance, queue time) | 14sp | 500 | 18sp | |
| Status badges, micro-tags | 12sp | 700 | 16sp | Uppercase, +0.5sp letter-spacing |

- **Minimum size:** 14sp for any text a student reads to decide — dish name,
  establishment name, price, distance, queue time. Badges and micro-tags are contextual labels rather than
  decision-critical text and sit at the 12sp accessibility floor.
- **Dynamic type.** The layout is built to reflow rather than truncate when
  the system font scale is increased: feed cards grow vertically and the
  price badge wraps below the name instead of clipping. No text in the feed
  is placed in a fixed-height container. This is a design commitment for
  the build phase — the current static Stitch mockups don't yet exercise
  different font-scale settings, so it hasn't been visually verified.

### 2.3 Icons and Images

Two parts of the original plan turned out to be ahead of what's actually
in the current Stitch export, and it's more useful to log that gap now
than to describe the intention as if it were already built:

- **Icons are currently emoji**, not the outline
  icon set described in the original design intent. Material Symbols
  Outlined is loaded via Google Fonts in the page `<head>`, but it isn't
  applied to a single element in either version — it's an unused import
  right now. Swapping the emoji for that already-loaded outline set is a
  small, low-risk fix for the next iteration, and would actually deliver
  the "one consistent icon language across filters, navigation, and
  status badges" goal instead of only stating it.
- **There are no photos in the current mockups.** No image element exists
  anywhere across either version's four screens. The location card
  communicates the entrance with text only today, not a storefront
  photo. Showing that photo at real size, and showing an explicit "no
  photo yet" state when one is missing, not something the Stitch
  screens demonstrate yet.
- **Dish photos stay optional** on the publication form
  and are meant to only appear as a small thumbnail in the feed, because
  the priority on the establishment side is a form an owner can finish in
  under a minute, one-handed, mid-shift. Since the posting
  form itself isn't in this iteration, this is carried forward as
  a requirement for next MS, not a decision already reflected anywhere on
  screen.

### 2.4 UI Prototype

The prototype lives in Google Stitch, building on the team's MS2
low-fidelity prototype and moving it toward the
Daily Menu Feed direction selected in MS3. During this MS6 iteration, the
visual direction shifted from an initial Flat/Editorial style (V1) to the
current Neo-Flat / Bold Pop style — solid black borders, flat
high-contrast colors, no soft shadows — which is the version documented before.

- [MS2 prototype (starting point)](https://stitch.withgoogle.com/projects/12917237623612741830) — *Campus Food Explorer*, low-fidelity
- [Current iteration (Daily Menu Feed, V2 Neo-Flat)](https://stitch.withgoogle.com/projects/6680127138406851432) — active prototype for this deliverable

Screens covered so far: home feed, filter/search screen, publication detail. Each one traces back to a
functional or quality scenario defined earlier in the wiki.

### 2.5 Navigational Patterns

- **Persistent bottom tab bar, as built:** Menú, Sorteo, Filtros,
  Publicar. There's no separate Profile tab in the current export — a
  small avatar/initials chip in the header ("JD") covers that role
  instead, which keeps the bar itself to the four things a student
  actually does under time pressure.
- **"Elige por Mí" holds a full nav slot, not just a button on a
  card.** That's a deliberate step up from a secondary action to a
  primary destination, and it lines up directly with Diego's persona: for
  someone deciding under real time pressure, "just choose for me" earns a
  first-class path rather than staying an afterthought.
- **Filters live in their own dedicated screen, not a pinned chip row on
  the feed.** V1 had a free-text search bar ("¿Qué se te antoja almorzar
  hoy?"); V2 dropped it in favor of a single "Filtrar" button that opens
  a full filter screen (budget, time available, dietary restriction,
  payment method). Typing a query is a worse fit than tapping a button
  for someone walking between buildings with one hand free, so the
  simplification is worth keeping — though moving filters off the feed
  screen trades away the "no settings menu to dig through" goal from the
  original constraint.
- **Single-view forms for time-constrained tasks** remains the plan for
  the establishment posting form and the student onboarding. Neither exists in the current Stitch export yet (§2.4), so this
  is a build requirement carried into MS7, not something the current
  screens already confirm.
- **Non-happy-path states still need their own screens.** "No menu
  published today", "Insufficient information" on the
  waiting-time or accuracy card, and the offline
  cached-feed banner aren't in either Stitch version yet — the
  same MS7 gap noted before, so the app doesn't yet demonstrate that
  missing data avoids reading as an absence of options, even though that
  remains the design commitment.
