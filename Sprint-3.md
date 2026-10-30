# Sprint 3: Implementation, connectivity and analytics

This page tracks the iOS subgroup (Kevin Álvarez and Juan Esteban Rojas) and its changes to the shared
backend. [Sprint 2](../wiki/Sprint-2) remains the historical record, including Android contributions.
The Android subgroup must add its own Sprint 3 implementation and evidence; iOS changes do not establish
completion for Android. Code, automated checks, real-device evidence and pilot results are recorded separately.

## 1. Plan, ownership and integration

Deadline: **31 October 2026, 05:00 America/Bogota** (10:00 UTC).
[iOS milestone](https://github.com/k-alvarezr/UniEat---iOS/milestone/4) ·
[backend milestone](https://github.com/EstebanRojas01/UniEat---iOS-Back/milestone/1).

| Owner | Work and tracked acceptance criteria |
|---|---|
| Kevin | [#30 BQ-08](https://github.com/k-alvarezr/UniEat---iOS/issues/30), [#32 concurrency](https://github.com/k-alvarezr/UniEat---iOS/issues/32), [#34 storage](https://github.com/k-alvarezr/UniEat---iOS/issues/34), [#36 connectivity](https://github.com/k-alvarezr/UniEat---iOS/issues/36), [#38 caching](https://github.com/k-alvarezr/UniEat---iOS/issues/38), [backend #14](https://github.com/EstebanRojas01/UniEat---iOS-Back/issues/14) |
| Juan Esteban | [#29 BQ-04 clarity](https://github.com/k-alvarezr/UniEat---iOS/issues/29), [#31 concurrency, closed](https://github.com/k-alvarezr/UniEat---iOS/issues/31), [#35 connectivity](https://github.com/k-alvarezr/UniEat---iOS/issues/35), [#37 caching](https://github.com/k-alvarezr/UniEat---iOS/issues/37), [#43 new BQ-07](https://github.com/k-alvarezr/UniEat---iOS/issues/43), [#48 Spanish comments](https://github.com/k-alvarezr/UniEat---iOS/issues/48), [backend #15](https://github.com/EstebanRojas01/UniEat---iOS-Back/issues/15) |
| Both | [#39 documentation](https://github.com/k-alvarezr/UniEat---iOS/issues/39), [#44 device validation, ethics video and delivery](https://github.com/k-alvarezr/UniEat---iOS/issues/44) |

Baseline: Juan's storage [PR #40](https://github.com/k-alvarezr/UniEat---iOS/pull/40), concurrency
[#41](https://github.com/k-alvarezr/UniEat---iOS/pull/41), and Kevin's preparation
[#42](https://github.com/k-alvarezr/UniEat---iOS/pull/42) are integrated into iOS `main`.
Preparation split presentation state into feature ViewModels, retained per-entity domain models, introduced
the reporting Facade, protected session boundaries, and made report retries keep their identity and observation time.

Sprint 3 code is proposed in [iOS #45](https://github.com/k-alvarezr/UniEat---iOS/pull/45) and
[backend #16](https://github.com/EstebanRojas01/UniEat---iOS-Back/pull/16).
Backend #16 is stacked on the still-required [preparation #13](https://github.com/EstebanRojas01/UniEat---iOS-Back/pull/13).
Review/merge #13 before #16, apply migrations in order, deploy `api-v1`, and then distribute the app and dashboard.
A passing PR does not deploy the service or supply device evidence. Juan's remaining issues stay assigned to him.
Juan's newer feed-loading fix [#47](https://github.com/k-alvarezr/UniEat---iOS/pull/47), commit `ebdf3a7`,
is now merged into `main` and included in the proposed Sprint 3 branch: a cached view being refreshed says “Actualizando menús…”
while the request is pending. His original branch and authorship are preserved.

## 2. Feature inventory

| Feature carried from Sprint 2 | Sprint 3 behavior / owner |
|---|---|
| Sign-in, registration, profile and effective roles | Supabase Auth / Keychain and server role checks retained; generation checks prevent old responses restoring another session; connectivity errors remain actionable |
| Today's menus / BQ-03 | Kevin: online ranking retained; per-filter durable snapshots plus unfiltered offline catalog; cache age, retry and expired/closed exclusions |
| Budget, diet, time, area and payment filters | Kevin: API online; compatible offline catalog filtering, with constraints checked on the same dish and honest missing evidence |
| Pick for me | Kevin: shared applied feed/filters, including offline; no invented ranking or queue estimate |
| Saved menus | Kevin: relational SavedMenu/SavedDish, user isolation, migration and recovery across launches |
| Detail validity, versions, reported changes / BQ-04 | Juan's behavior retained; his remaining offline and NSCache improvements stay in #35/#37; clarity in #29 is a continuation of BQ-04 |
| Wait observations, selection and self-reported arrival | Existing actions retained; numeric observations and explicit excessive-line complaints are distinct |
| Community reports | Existing durable SwiftData outbox, original version, retry UUID and observed time preserved; rejection stays visible for review |
| Publish, edit, close and restore draft | Juan's async file I/O, optimistic version checks and server authorization retained; his remaining offline work is #35 |
| Establishment request, approval and role administration | Existing server-authorized flows retained; no offline approval or permission inference |
| Admin dashboard and restaurant metrics | One shared dashboard/pipeline, role-scoped restaurant metrics retained; Kevin adds BQ-08 to iOS and HTML; Juan adds BQ-07 through separate tasks |
| Offline and insufficient-wait states | Per-feature recovery described below; no replacement of unknown waits by zero |

## 3. Business questions

| BQ | Author / type | Rationale and status |
|---|---|---|
| BQ-03 | Kevin / type 2, Sprint 2 | Contextual menu selection; retained as the online source of ranking |
| BQ-04 | Juan / type 2, Sprint 2 | Publication validity and reported changes; retained and improved, not counted as Juan's new BQ |
| **BQ-08** | **Kevin / type 3, Sprint 3** | Original [Sprint 1 question](../wiki/Sprint-1#6-business-questions): does displaying the wait indicator reduce an initial selection followed within ten minutes by an excessive-line complaint or another establishment choice? Implemented in proposed iOS/backend PRs; real pilot data pending |
| **BQ-07** | **Juan / type 3, Sprint 3** | Original Sprint 1 question: compare perceived menu accuracy when positive confirmations are available versus outdated-only reports. Planned in #43 / backend #15; implementation and evidence pending |

For BQ-07, both variants need the **same post-visit assessment**. Compare accuracy among completed common
assessments and show response rates in both variants. The count of positive confirmations alone is not a fair
comparison because only one variant can submit them. Assignment infrastructure can be reused while metrics,
eligibility and interface remain specific to BQ-07.

### BQ-08 pipeline and definitions

```mermaid
flowchart LR
    Consent[Voluntary student opt-in] --> Assign[Server session assignment]
    Assign --> A[(experiment_assignments)]
    A --> UI[Control hides wait / treatment shows wait]
    UI --> Queue[Persisted events with exposure metadata]
    Queue --> API[events/batch: ownership and assignment validation]
    API --> E[(interaction_events)]
    Report[Explicit long-line report with observedAt] --> R[(community_reports)]
    A --> SQL[bq08_snapshot]
    E --> SQL
    R --> SQL
    SQL --> Dash[admin/dashboard: shared iOS and HTML panel]
```

Participation is voluntary in student Profile and may be disabled. Server assignment is random and stable for
user/session/experiment; retries cannot select a variant. Both groups retain the same menu ranking. Control
hides wait values and wait fragments in explanations across cards and detail. Failed assignment leaves the
normal app available and does not label events as pilot observations.

An eligible exposure is an actually visible feed card with live source and available wait evidence, tied to the
same assignment, user, session, publication and version. Control records available=true/shown=false;
treatment records available=true/shown=true. Offline copies and insufficient evidence are excluded.
The first eligible selection per assigned session starts follow-up. Only windows with ten minutes elapsed
enter the denominator; ongoing windows are displayed separately.

Outcome is an explicit `long_line` complaint **without a numeric observed wait**, or another selection at a
different establishment by the same iOS user in `(initial selection, +10 minutes]`. A numeric wait observation
is not a complaint; selecting another dish at the same establishment is not a switch. Both outcomes together
count once. Delayed report uploads retain observation time and can revise the aggregate.

PostgreSQL computes 7/28-day counts and rates. Each group requires five completed selections before its rate
is shown; the treatment-minus-control difference requires both groups. The HTML and iOS admin dashboard use
the same response, include sample sizes, and never insert sample figures to fill an empty panel.
Five is a display threshold, not statistical significance. Voluntary enrollment, repeated users, possible
carryover across sessions and unobserved dissatisfaction limit causal claims. Selection is not purchase.

Technical contract, deployment and SQL/test definitions:
[backend design](https://github.com/EstebanRojas01/UniEat---iOS-Back/blob/feat/sprint3-bq08-pilot/docs/sprint3-bq08.md).
There are no production pilot results claimed on this page.

## 4. Architecture, threading and local storage

`AppStore` composes dependencies and navigation. Feature ViewModels own presentation actions/state;
domain entities remain shared across views. `ReportingFacade` coordinates queue/save/send/acknowledgement.
Observer updates propagate shared session, feed and connectivity changes without duplicating those values.

| Owner / strategy | Location and decisions | Why |
|---|---|---|
| Kevin: bounded child tasks | `FeedImageStore.prefetch`, `withTaskGroup`, up to four children; ImageIO processing in utility detached task; cancellation when account/feed changes | Overlap I/O while bounding network pressure and keeping image decoding off the UI actor |
| Kevin: persistence actor | `LocalContentService` constructs `LocalContentStore` (`@ModelActor`) on utility executor; own ModelContext on the shared container, Sendable results returned to MainActor | Serialize database work without passing mutable SwiftData objects between actors |
| Juan: existing concurrent detail and account work | `async let` cached detail/network and account/establishments; detached utility detail/draft file reads retained from #41; issue #31 is closed | Display cached detail during network wait and overlap independent reads; explain the implemented scopes/cancellation and verify them during device review |
| Shared reporting | Bounded TaskGroup retry with session preflight; database acknowledgements remain on its owner actor | Preserve identity, user isolation and pending work through failures |

| Storage | Data and scope | Rationale |
|---|---|---|
| One SwiftData container | Existing `MenuSnapshot` → `PendingReport`; added `SavedMenu` → `SavedDish` (inverse/cascade); `FeedCacheRecord` | Preserve Juan's outbox and use relational saved dishes; user keys keep account content separate |
| Migration | Old per-user UserDefaults saved-menu values; duplicate-safe import and commit before removing old key | Preserve existing saves, including interrupted migration/retry |
| Durable feed | Up to 24 filter snapshots plus one unfiltered catalog per user | Restore exact filters or compute offline choices from known menus after relaunch |
| Local files | Juan's detail JSON and draft retained; SHA256-named public JPEG thumbnails in Caches, atomic writes, max 720 px | Useful offline snapshots and smaller image I/O; OS may purge Caches |
| Preferences / Keychain | Filters, per-user pilot opt-in and events in preferences; auth credentials in Keychain | Small settings/retry values, separated from relational entities and image data |

An open/migration failure keeps the original store and exposes a recoverable error. New reports are not
reported as saved when persistence fails. Tests include opening the prior report schema on disk and adding
saved content without deleting its reports. Account changes clear presentation/caches, while owner-scoped
pending work stays available to its owner.

## 5. Eventual connectivity by feature

| View / scenario | Implemented behavior and recovery | Owner / status |
|---|---|---|
| Today loses network after load | Dated stored feed/catalog; expired/known-closed menus removed; explicit retry/pull refresh; no false online empty-search success | Kevin, proposed #45 |
| Filters change offline | Local catalog checks budget/diet on same dish, time/area/payment where known; keeps server order and identifies copied context | Kevin, proposed #45 |
| Saved menus after offline relaunch | Actor reads relational values; account-scoped saved date; opens saved snapshot; detail refresh remains available | Kevin, proposed #45 |
| Pick for me offline | Uses the same filtered local feed; excludes expired choices and does not invent wait estimates | Kevin, proposed #45 |
| No compatible copy/catalog | Clear update failure and retry; no fabricated results | Kevin, proposed #45 |
| Detail, reporting, publishing | Existing concurrent cached detail, durable retry and draft preserved; complete per-view evidence/improvements stay in #35 | Juan, remaining work |
| Dashboard unavailable | Existing error/retry and last response behavior retained; dedicated NSCache/LRU strategy is #37 | Juan, remaining work |
| Role changes or approvals without network | Require server response; never grant access from stale client inference | Existing protection |

GPS can operate without internet using downloaded coordinates; Maps routing has its own connectivity.
The server remains authority for unknown remote closures, permissions and live ranking. `ServerClock` advances
from server time with uptime during the process; a cold offline launch estimates elapsed time from the stored
reference and local clock, so copies remain explicitly identified until resynchronization.

## 6. Caching policies

| Cache / owner | Parameters and invalidation | Justification |
|---|---|---|
| Feed NSCache / Kevin | User + normalized filters; TTL 30 s; countLimit 12; encoded JSON cost target 4 MiB; clear on account change; forced refresh bypasses it | Fast back navigation without stale filters or cross-user JSON; NSCache may evict earlier |
| Kingfisher 8.14.0 / Kevin | 50 MiB / 100 images in memory, 100 MiB / seven days on disk; downsample and cancel disappearing image work | Reuse downloaded images and reduce decoding/network; offline uses cached image/local thumbnail |
| Hashed thumbnail files / Kevin | Seven days, 50 MiB; delete oldest/expired JPEGs; public image URLs only | Bounded smaller offline image copies, independent of protected account JSON |
| Durable feed / Kevin | Account/filter snapshots, capped count, freshness date and validity checks | Recovery across process launches; not presented as live data |
| Detail NSCache and panel LRU / Juan | Parameters and evidence to be supplied in #37 | Separate responsibility; not claimed complete by Kevin's cache implementation |

Authenticated API responses use an ephemeral transport without URLCache; application cache keys supply the
identity/filter boundary. Public photos can share cache across accounts. Memory, latency and energy parameters
are initial policies; device measurements have not been performed.

## 7. Verification and evidence register

Backend automated validation passed: **37 domain tests, 26 API integration tests and 32 pgTAP assertions**,
including previous regressions ([final backend CI run](https://github.com/EstebanRojas01/UniEat---iOS-Back/actions/runs/41000701116)).
The BQ-08 fixtures are synthetic, transaction-rolled-back tests; they are not user evidence.
iOS final CI passed **12 core tests, the simulator build and 22 application XCTest tests** on commit
`e339de7`, including migration, user boundaries, TTL, offline filtering, pilot visibility, cached-first loading,
cached-to-live exposure and bounded thumbnail processing
([CI run](https://github.com/k-alvarezr/UniEat---iOS/actions/runs/41001226154)).
Both Sprint 3 PRs are ready for review. [iOS #45 checks](https://github.com/k-alvarezr/UniEat---iOS/pull/45/checks)
remain the source of the latest result if new commits are added.

| Required evidence | Who records it | Status / destination |
|---|---|---|
| Real iPhone: online load → save → airplane mode → relaunch → Today/Filters/Saved/Pick for me → reconnect | Kevin | Pending; add screenshots and commit/device/iOS details in #44 and here |
| Real iPhone: detail/report/publish recovery and partner's concurrency/cache strategies | Juan | Pending his remaining tasks and device evidence |
| Real pilot control/treatment and same-period iOS/HTML dashboard | Both | Pending deployment and voluntary participants; no efficacy claim yet |
| Readable screenshots for each implemented strategy/view | Each author | Pending real captures; no substitute mockups |
| Six-minute ethics video | Team | Pending recording, accessible link and course-rubric verification |
| Cross-explanation of partner's code | Both | Rehearse actor ownership, TaskGroup, persistence, cache invalidation and per-view failure recovery |
| Bloque Neón repository submission and TA real-device coordination via Teams | Team | Pending human submission; no messages sent by this implementation work |

Record evidence before the deadline and verify link permissions. The PDFs remain the assignment references;
this page documents implementation and outstanding delivery work, not a completed viva voce or submission.
Detailed iOS rationale and review scenarios:
[implementation notes](https://github.com/k-alvarezr/UniEat---iOS/blob/feat/sprint3-kevin-offline-pilot/docs/sprint3.md).
