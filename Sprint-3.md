# Sprint 3: Implementation, connectivity and analytics

This page tracks the iOS subgroup (Kevin Álvarez and Juan Esteban Rojas) and its changes to the shared
backend. [Sprint 2](../wiki/Sprint-2) remains the historical record, including Android contributions.
The Android subgroup (Camilo Molina, Samuel Rozen and Juan José Murillo) records its Sprint 3 work in the
**Android** subsection of each section below; iOS changes do not establish completion for Android, and Android
changes do not establish completion for iOS. Code, automated checks, real-device evidence and pilot results are recorded separately.

Integrated iOS baseline: `67a3519` (#45 and Juan's #47/#49/#51). Integrity corrections and performance
improvements are under review in #52/#53; complete per-screen offline recovery and a bounded local-filter
LRU are in [#61](https://github.com/k-alvarezr/UniEat---iOS/pull/61). Backend code is on `main` through direct commits/push.
The shared Supabase environment was deployed and verified on 30 October; human evidence remains pending.

## 1. Plan, ownership and integration

Deadline: **31 October 2026, 05:00 America/Bogota** (10:00 UTC).
[iOS milestone](https://github.com/k-alvarezr/UniEat---iOS/milestone/4) ·
[backend milestone](https://github.com/EstebanRojas01/UniEat---iOS-Back/milestone/1).

The existing project preserves Sprint 2 history and now includes the
[Sprint 3 Kanban](https://github.com/users/k-alvarezr/projects/2/views/6), filtered by both milestones.
Kevin is admin and Juan has Write access. Flow: Backlog → Ready → In progress → In review → Done.
Implementation with an open review is In review; device tests, measurements and delivery remain pending
until there is actual evidence. Issue closure does not substitute for meeting another issue's criteria.

| Owner | Work and tracked acceptance criteria |
|---|---|
| Kevin | [#30 BQ-08](https://github.com/k-alvarezr/UniEat---iOS/issues/30), [#32 concurrency](https://github.com/k-alvarezr/UniEat---iOS/issues/32), [#34 storage](https://github.com/k-alvarezr/UniEat---iOS/issues/34), [#36 connectivity](https://github.com/k-alvarezr/UniEat---iOS/issues/36), [#38 caching](https://github.com/k-alvarezr/UniEat---iOS/issues/38), [backend #14](https://github.com/EstebanRojas01/UniEat---iOS-Back/issues/14) |
| Juan Esteban | [#29 BQ-04 clarity](https://github.com/k-alvarezr/UniEat---iOS/issues/29), [#31 concurrency, closed](https://github.com/k-alvarezr/UniEat---iOS/issues/31), [#35 connectivity](https://github.com/k-alvarezr/UniEat---iOS/issues/35), [#37 caching](https://github.com/k-alvarezr/UniEat---iOS/issues/37), [#43 new BQ-07](https://github.com/k-alvarezr/UniEat---iOS/issues/43), [#48 Spanish comments](https://github.com/k-alvarezr/UniEat---iOS/issues/48), [backend #15](https://github.com/EstebanRojas01/UniEat---iOS-Back/issues/15) |
| Both | [#39 documentation](https://github.com/k-alvarezr/UniEat---iOS/issues/39), [#44 device validation, ethics video and delivery](https://github.com/k-alvarezr/UniEat---iOS/issues/44) |

Implementation issues #30/#32/#34/#38 and backend #14 are now closed with integrated code and CI evidence.
#36 remains open for physical evidence. Juan's #31/#33/#46/#48/#50 are closed.
Kevin's optimization tasks are [#54 clock](https://github.com/k-alvarezr/UniEat---iOS/issues/54),
[#55 session cleanup](https://github.com/k-alvarezr/UniEat---iOS/issues/55),
[#56 drafts/events](https://github.com/k-alvarezr/UniEat---iOS/issues/56),
[#57 feed/catalog](https://github.com/k-alvarezr/UniEat---iOS/issues/57) and
[#58 shared images](https://github.com/k-alvarezr/UniEat---iOS/issues/58), with review/integration in #52/#53.
Juan owns [#59 cross-review and iPhone regressions](https://github.com/k-alvarezr/UniEat---iOS/issues/59)
and [#60 Instruments measurements](https://github.com/k-alvarezr/UniEat---iOS/issues/60), linked as concrete
subtasks of #39/#44. [#62](https://github.com/k-alvarezr/UniEat---iOS/issues/62) tracks Kevin's cross-screen
offline recovery, cached-account navigation and filter LRU in #61. Ownership follows actual work;
issues are not closed or duplicated merely to equalize counts.
Closing an implementation task does not imply completion of physical evidence or delivery.

Baseline: Juan's storage [PR #40](https://github.com/k-alvarezr/UniEat---iOS/pull/40), concurrency
[#41](https://github.com/k-alvarezr/UniEat---iOS/pull/41), and Kevin's preparation
[#42](https://github.com/k-alvarezr/UniEat---iOS/pull/42) are integrated into iOS `main`.
Preparation split presentation state into feature ViewModels, retained per-entity domain models, introduced
the reporting Facade, protected session boundaries, and made report retries keep their identity and observation time.

iOS #45 is integrated. Juan added Spanish comments (#49) and refined reporting/session/presentation (#51).
Those changes remain the baseline. [#52](https://github.com/k-alvarezr/UniEat---iOS/pull/52) covers
clock/session/durability corrections; [#53](https://github.com/k-alvarezr/UniEat---iOS/pull/53) covers
feed/images and is stacked on #52. #61 is stacked on #53. Review/integrate **#52 → #53 → #61**, updating
each dependent base to `main` after its prerequisite is integrated. Juan reviews the front; no approval
or merge is claimed before it occurs.

Backend PR #13/#16 were closed after adopting direct commits/push to `main`; their code was retained.
Subsequent backend corrections are integrated in `bb7bd6d`. There is no backend PR acceptance dependency.
The shared `unieat-dev` Supabase environment now has all 12 migrations and `api-v1` version **12**
(`ACTIVE`, revision `e269969`, deployed 30 October at 07:43 America/Bogota). Its Supabase client is
pinned to the already tested version 2.117.2.
Juan's BQ-10 and demo-refresh objects were already present and were verified before reconciling their
migration history. New report-retry/BQ-08 migrations were applied after a transaction-rolled-back rehearsal.
[Deployment record](https://github.com/EstebanRojas01/UniEat---iOS-Back/blob/main/docs/supabase-deployment-2026-10-30.md)
contains the deployed revision and checks. Juan's remaining issues stay assigned to him.
Juan's newer feed-loading fix [#47](https://github.com/k-alvarezr/UniEat---iOS/pull/47), commit `ebdf3a7`,
is merged into `main` and retained in the optimization branches: a cached view being refreshed says “Actualizando menús…”
while the request is pending. His original branch and authorship are preserved.

### Android: plan and ownership

[Android repository](https://github.com/cmolina12/UniEat-Android) ·
[Sprint 3 milestone](https://github.com/cmolina12/UniEat-Android/milestone/2) ·
[Sprint 3 Kanban](https://github.com/users/cmolina12/projects/3). Each feature is developed on its own branch
and integrated through a pull request; issues carry the owner's name in the title and are assigned to that owner.

| Owner | Android issues |
|---|---|
| Camilo | BQ-10 [#41](https://github.com/cmolina12/UniEat-Android/issues/41) [#42](https://github.com/cmolina12/UniEat-Android/issues/42) [#43](https://github.com/cmolina12/UniEat-Android/issues/43) [#44](https://github.com/cmolina12/UniEat-Android/issues/44) (A/B variant [#38](https://github.com/cmolina12/UniEat-Android/issues/38)–[#40](https://github.com/cmolina12/UniEat-Android/issues/40) dropped, see §3), local storage [#47](https://github.com/cmolina12/UniEat-Android/issues/47), multithreading [#48](https://github.com/cmolina12/UniEat-Android/issues/48), caching [#49](https://github.com/cmolina12/UniEat-Android/issues/49), eventual connectivity in his views [#75](https://github.com/cmolina12/UniEat-Android/issues/75). All closed. |
| Samuel | Sprint 3 BQ [#50](https://github.com/cmolina12/UniEat-Android/issues/50). Open. |
| Juan José | Sprint 3 BQ [#51](https://github.com/cmolina12/UniEat-Android/issues/51), BQ-11 backend and dashboard [#79](https://github.com/cmolina12/UniEat-Android/issues/79) [#80](https://github.com/cmolina12/UniEat-Android/issues/80), BQ-06 measured wait [#81](https://github.com/cmolina12/UniEat-Android/issues/81), storage [#82](https://github.com/cmolina12/UniEat-Android/issues/82), multithreading [#83](https://github.com/cmolina12/UniEat-Android/issues/83), caching [#84](https://github.com/cmolina12/UniEat-Android/issues/84), connectivity [#85](https://github.com/cmolina12/UniEat-Android/issues/85), wiki [#86](https://github.com/cmolina12/UniEat-Android/issues/86). Open. |
| Team | Strategy inventory [#45](https://github.com/cmolina12/UniEat-Android/issues/45), connectivity in every feature [#46](https://github.com/cmolina12/UniEat-Android/issues/46), wiki [#52](https://github.com/cmolina12/UniEat-Android/issues/52)–[#54](https://github.com/cmolina12/UniEat-Android/issues/54), ethics video [#55](https://github.com/cmolina12/UniEat-Android/issues/55), real device [#56](https://github.com/cmolina12/UniEat-Android/issues/56), Firebase APK [#57](https://github.com/cmolina12/UniEat-Android/issues/57), Bloque Neón [#58](https://github.com/cmolina12/UniEat-Android/issues/58). |

Camilo's Sprint 3 pull requests: [#61](https://github.com/cmolina12/UniEat-Android/pull/61)–[#74](https://github.com/cmolina12/UniEat-Android/pull/74), [#76](https://github.com/cmolina12/UniEat-Android/pull/76), [#77](https://github.com/cmolina12/UniEat-Android/pull/77), [#78](https://github.com/cmolina12/UniEat-Android/pull/78) in Android and [backend #9](https://github.com/EstebanRojas01/UniEat---iOS-Back/pull/9)–[backend #12](https://github.com/EstebanRojas01/UniEat---iOS-Back/pull/12) in the
shared backend. Samuel's and Juan José's Sprint 3 work is recorded by them in their issues above.

#### Android: changes after the Sprint 2 feedback

| Sprint 2 feedback | What changed |
|---|---|
| *"BQ-01 instrumentation remains incomplete because backend ingestion and aggregation are unclear."* | The pipeline is complete end to end (Samuel, [Android #24](https://github.com/cmolina12/UniEat-Android/pull/24), [backend #3](https://github.com/EstebanRojas01/UniEat---iOS-Back/pull/3)). **Capture:** each feed load is stored on the phone with connection type, device model, OS version, timestamps and outcome. **Ingestion:** WorkManager uploads settled records to `POST /telemetry/feed-loads` when there is network; `load_id` is the primary key of `feed_load_telemetry`, so a retried upload is not counted twice. **Aggregation:** PostgreSQL `feed_load_summary(p_days)` groups by connection, device, OS and hour; failure rate = failures / (rendered + failures), abandoned loads are reported apart, and p95 uses `percentile_disc(0.95)`. **Visualization:** `GET /telemetry/feed-loads/summary` (admin only, Type 1 question for the team) feeds the BQ-01 card in Rendimiento. |
| *"The feed architectural tactics are identified, but their table lacks individual explanations."* | Each feed tactic (Juan José's feed slice) explained below. |
| *"No Kanban board linked."* | The [Android Sprint 3 board](https://github.com/users/cmolina12/projects/3) is linked in §1 and every Android issue is on it, next to the [iOS board](https://github.com/users/k-alvarezr/projects/2/views/6). |
| "Elegir este menú" gave no visual feedback (noted in the Sprint 2 review of the detail) | The button turns into a confirmation and a second tap is not counted again ([#98](https://github.com/cmolina12/UniEat-Android/pull/98)). |

| Feed tactic | Where | What it does | Why |
|---|---|---|---|
| Single error envelope | [ApiClient.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/remote/ApiClient.kt) | Every backend error arrives as `{error: {code, message}}` and becomes one `ApiException` with that code | The screen reacts to the code, not to text: `OFFLINE` shows the saved copy, `AUTH_REQUIRED` returns to the login, `GONE` removes the menu. One place maps errors for every view |
| Server clock | [FeedViewModel.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/ui/feed/FeedViewModel.kt), [ServerClock.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/ui/common/ServerClock.kt) | `clockOffset = serverNow − device time`; "vigente / por vencer" is computed with the server's time | A phone with a wrong clock would show an expired menu as valid, or hide a valid one. A saved copy keeps its offset, so validity stays correct offline |
| Timeouts on every request | [ApiClient.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/remote/ApiClient.kt) | Connect 5 s, silence 8 s, whole request 30 s (Sprint 3) | No endless spinner: a dead link fails in seconds and the view falls back to its saved copy, while a slow answer can still finish |
| Stale responses discarded | [FeedViewModel.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/ui/feed/FeedViewModel.kt) | Filters are collected with `collectLatest`, which cancels the request in flight when the filters change | A slow answer for the old filters can never overwrite the results of the new ones |

## 2. Feature inventory

| Feature carried from Sprint 2 | Sprint 3 behavior / owner |
|---|---|
| Sign-in, registration, profile and effective roles | Supabase Auth / Keychain and server role checks retained; generation checks prevent old responses restoring another session; connectivity errors remain actionable |
| Today's menus / BQ-03 | Kevin: online ranking retained; per-filter durable snapshots plus unfiltered offline catalog; cache age, retry and expired/closed exclusions |
| Budget, diet, time, area and payment filters | Kevin: API online; compatible offline catalog filtering, with constraints checked on the same dish and honest missing evidence |
| Pick for me | Kevin: shared applied feed/filters, including offline; no invented ranking or queue estimate |
| Saved menus | Kevin: relational SavedMenu/SavedDish, user isolation, migration and recovery across launches |
| Detail validity, versions, reported changes / BQ-04 | Juan's behavior retained; #61 adds local-first behavior without a network path and reconnection refresh; his evidence/NSCache stay in #35/#37; clarity in #29 continues BQ-04 |
| Wait observations, selection and self-reported arrival | Existing actions retained; numeric observations and explicit excessive-line complaints are distinct |
| Community reports | Existing durable SwiftData outbox, original version, retry UUID and observed time preserved; rejection stays visible for review |
| Publish, edit, close and restore draft | Juan's file draft, optimistic versions and authorization retained; #52 adds debounced/lifecycle persistence and errors, #53 invalidates feed/catalog after mutation; remaining per-view evidence/work is #35 |
| Establishment request, approval and role administration | Existing server-authorized flows retained; no offline approval or permission inference |
| Admin dashboard and restaurant metrics | One shared dashboard/pipeline, role-scoped restaurant metrics retained; Kevin adds BQ-08 to iOS and HTML; Juan adds BQ-07 through separate tasks |
| Offline and insufficient-wait states | Per-feature recovery described below; no replacement of unknown waits by zero |

### Android: feature inventory

Sprint 2 features (see [Sprint 2 §2](../wiki/Sprint-2#android-functionality)) are all retained. Sprint 3 additions
and changes by Camilo:

| Feature | Sprint 3 behavior | PR |
|---|---|---|
| Account creation | Register from the login screen, with the same validation rules as iOS | [#61](https://github.com/cmolina12/UniEat-Android/pull/61) |
| Establishment photos | Coil-loaded photos in the feed cards and the detail, with a placeholder when missing | [#64](https://github.com/cmolina12/UniEat-Android/pull/64) |
| Validity in the feed | "Vence a las HH:MM" on each card; clearer diet text | [#65](https://github.com/cmolina12/UniEat-Android/pull/65) |
| Restaurant flow (as in iOS) | Publicar (create, edit, close a menu), Mis establecimientos (request an establishment with a map pin), Admin (approve requests, change roles) | [#66](https://github.com/cmolina12/UniEat-Android/pull/66) |
| BQ-10 "No encontré el local" | New report kind from the report sheet and a link in the location card; BQ-10 card in Rendimiento | [#67](https://github.com/cmolina12/UniEat-Android/pull/67), [#68](https://github.com/cmolina12/UniEat-Android/pull/68) |
| Offline report queue | Reports made without signal are stored and sent automatically when it returns | [#69](https://github.com/cmolina12/UniEat-Android/pull/69) |
| Offline Rendimiento, Perfil, Publicar, Mis establecimientos, Admin | Last result saved with its time; drafts kept; network-only actions disabled with a reason | [#70](https://github.com/cmolina12/UniEat-Android/pull/70)–[#74](https://github.com/cmolina12/UniEat-Android/pull/74) |
| Recent menu details in memory | A menu opened again appears at once and refreshes in the background | [#76](https://github.com/cmolina12/UniEat-Android/pull/76) |
| Emulator test fixes | Rendimiento ignores outdated period responses; Publicar says what is missing and allows cancelling an edit; a double tap no longer opens the detail twice | [#77](https://github.com/cmolina12/UniEat-Android/pull/77) |
| Slow network | A dead link is detected in seconds, a slow answer is allowed to finish; the saved copy is shown with "Actualizando…" while the request is pending, and the notice appears when the signal drops after loading | [#78](https://github.com/cmolina12/UniEat-Android/pull/78), [#87](https://github.com/cmolina12/UniEat-Android/pull/87), [#88](https://github.com/cmolina12/UniEat-Android/pull/88) |

Feed, filters, recommendation and BQ-06 (Juan José) and login, session, profile and BQ-01 (Samuel) are carried from
Sprint 2; their Sprint 3 changes are tracked in their issues in §1.

## 3. Business questions

| BQ | Author / type | Rationale and status |
|---|---|---|
| BQ-03 | Kevin / type 2, Sprint 2 | Contextual menu selection; retained as the online source of ranking |
| BQ-04 | Juan / type 2, Sprint 2 | Publication validity and reported changes; retained and improved, not counted as Juan's new BQ |
| **BQ-08** | **Kevin / type 3, Sprint 3** | Original [Sprint 1 question](../wiki/Sprint-1#6-business-questions): does displaying the wait indicator reduce an initial selection followed within ten minutes by an excessive-line complaint or another establishment choice? Code integrated in iOS/backend; #53 improves exposure tracking without changing the definition. Backend v12 deployed and verified; real pilot evidence pending |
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
[backend design](https://github.com/EstebanRojas01/UniEat---iOS-Back/blob/main/docs/sprint3-bq08.md).
There are no production pilot results claimed on this page.

### Android business questions

| BQ | Author / type | Rationale and status |
|---|---|---|
| **BQ-10: Entrance Information Presentation** | Camilo / **Type 3** (feature analysis), [Sprint 1 §6.3](../wiki/Sprint-1#bq-10--entrance-information-presentation) | Do establishments with complete location references (pin, photo and entrance description) get more reported arrivals and fewer "couldn't find it" reports than establishments missing at least one? It evaluates whether the location card (BQ-05, Sprint 2) actually helps students reach the place. **Implemented end to end.** |
| Samuel's Sprint 3 BQ | Samuel | Tracked in [#50](https://github.com/cmolina12/UniEat-Android/issues/50). |
| **BQ-11: Attention by Food Category and Price Range** | Juan José / Type 4, [Sprint 1 §6.4](../wiki/Sprint-1#bq-11--attention-by-food-category-and-price-range) | Tracked in [#51](https://github.com/cmolina12/UniEat-Android/issues/51), [#79](https://github.com/cmolina12/UniEat-Android/issues/79), [#80](https://github.com/cmolina12/UniEat-Android/issues/80). |

#### BQ-10 pipeline and design decision

Sprint 1 defined BQ-10 as a controlled pilot (map and photo versus address only). Before building it, the production
coverage was checked ([#44](https://github.com/cmolina12/UniEat-Android/issues/44)): too few establishments had both a pin and a photo to split users into two variants,
and hiding the map from half the users would look like a defect to anyone testing the app. BQ-10 was therefore
implemented as an **observational** comparison between establishments that already differ in completeness; nothing
is hidden from any user. The variant issues [#38](https://github.com/cmolina12/UniEat-Android/issues/38)–[#40](https://github.com/cmolina12/UniEat-Android/issues/40) were closed as not planned.

1. **Event.** The student taps "No encontré el local" in the report sheet or the location card. The app sends
   `POST /reports` with kind `not_found` ([#67](https://github.com/cmolina12/UniEat-Android/pull/67)); offline, the report waits in the Room queue ([#69](https://github.com/cmolina12/UniEat-Android/pull/69)).
   Arrivals come from the existing "¿Ya llegaste? / Sí, llegué" prompt (`arrival` event).
2. **Storage and contract.** The backend accepts `not_found` as an observation, not as a pending menu correction
   ([backend #9](https://github.com/EstebanRojas01/UniEat---iOS-Back/pull/9)).
3. **Aggregation in PostgreSQL.** `location_completeness_snapshot(p_days)` classifies each establishment with a visible
   menu in the period as complete or incomplete, and counts location opens, arrivals, not-found reports and the
   not-found share per group ([backend #9](https://github.com/EstebanRojas01/UniEat---iOS-Back/pull/9), [backend #10](https://github.com/EstebanRojas01/UniEat---iOS-Back/pull/10)). Endpoint `GET /location-completeness`.
4. **Visualization.** BQ-10 card in Android Rendimiento (admins see both groups; restaurants also see what their
   establishment is missing) and a BQ-10 section in the shared HTML dashboard ([backend #11](https://github.com/EstebanRojas01/UniEat---iOS-Back/pull/11)). A notice is shown when a
   group has too few observations; the app only formats the numbers the server computes.

No production results are claimed: the demo catalog has 6 complete and 2 incomplete establishments, and the counts
come from testing.

## 4. Architecture, threading and local storage

`AppStore` composes dependencies and navigation. Feature ViewModels own presentation actions/state;
domain entities remain shared across views. `ReportingFacade` coordinates queue/save/send/acknowledgement.
Observer updates propagate shared session, feed and connectivity changes without duplicating those values.
The following policies include iOS corrections under review in #52/#53/#61, not an already released iOS build.

| Owner / strategy | Location and decisions | Why |
|---|---|---|
| Kevin: bounded child tasks | #53: `FeedImageStore.prefetch`, four child I/O tasks; per-URL coordinator bounds work across views/groups; shared Kingfisher manager/cache/processor with background decoding | Overlap I/O, share images across consumers and avoid a second download/disk route |
| Kevin: persistence actor | `LocalContentService` constructs `LocalContentStore` (`@ModelActor`) on utility executor; own ModelContext on the shared container, Sendable results returned to MainActor | Serialize database work without passing mutable SwiftData objects between actors |
| Juan: existing concurrent detail and account work | `async let` cached detail/network and account/establishments; detached utility detail/draft file reads retained from #41; issue #31 is closed | Display cached detail during network wait and overlap independent reads; explain the implemented scopes/cancellation and verify them during device review |
| Shared reporting | Bounded TaskGroup retry with session preflight; database acknowledgements remain on its owner actor | Preserve identity, user isolation and pending work through failures |

| Storage | Data and scope | Rationale |
|---|---|---|
| One SwiftData container | Existing `MenuSnapshot` → `PendingReport`; added `SavedMenu` → `SavedDish` (inverse/cascade); `FeedCacheRecord` | Preserve Juan's outbox and use relational saved dishes; user keys keep account content separate |
| Migration | Old per-user UserDefaults saved-menu values; duplicate-safe import and commit before removing old key | Preserve existing saves, including interrupted migration/retry |
| Durable feed | Up to 24 filter snapshots plus one unfiltered catalog per user | Restore exact filters or compute offline choices from known menus after relaunch |
| Local files | Juan's detail JSON/draft retained; #52 serializes file I/O, revokes old sessions and orders draft revisions; #53 stores downsampled public images in one Kingfisher cache with hashed paths | Durable draft and recoverable snapshots/images; late writes cannot recreate forgotten files; OS may purge Caches |
| Preferences / Keychain | Filters, per-user pilot opt-in/events and dated account snapshot in preferences; auth credentials in Keychain | Small settings/retry values; #61 restores navigation from a matching UUID snapshot, but privileged actions require fresh server verification |

An open/migration failure keeps the original store and exposes a recoverable error. New reports are not
reported as saved when persistence fails. Tests include opening the prior report schema on disk and adding
saved content without deleting its reports. Automatic expiration retains owner-scoped pending work.
Manual sign-out keeps Juan's warning/confirmation, attempts submissions and forgets indicated
reports/feed/detail/draft/events; bookmarks remain. #52 captures identity before waiting, rechecks it after,
revokes old work, serializes cleanup and waits before another login. Cleanup failures are visible.

### Android: multithreading and local storage

Multithreading uses Kotlin coroutines. The rule followed everywhere: disk and network work runs on
`Dispatchers.IO`; state for Compose is updated from `viewModelScope`, which runs on Main.

| Owner / strategy | Location | Why |
|---|---|---|
| Camilo: nested coroutines on IO | [PerformanceViewModel.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/ui/performance/PerformanceViewModel.kt): `viewModelScope.launch` → `withContext(io)` → four `async` requests (dashboard, BQ-01 feed loads, BQ-05, BQ-10) awaited together | The four requests are independent; in parallel the tab waits for the slowest one instead of the sum. The previous job is cancelled when the period changes, so a late answer cannot overwrite the new period ([#77](https://github.com/cmolina12/UniEat-Android/pull/77)) |
| Camilo: one coroutine on IO, result on Main | [ReportQueue.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/ReportQueue.kt), [PerformanceSnapshots.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/PerformanceSnapshots.kt), [OfflineStore.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/OfflineStore.kt): `withContext(Dispatchers.IO)` for every read/write; the caller resumes on Main | File and database access must never block the UI thread |
| Camilo: background work with constraints | [ReportFlushWorker.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/ReportFlushWorker.kt): WorkManager `CoroutineWorker`, `NetworkType.CONNECTED`, exponential backoff from 30 s, unique work (`KEEP`) | Sends queued reports when the signal returns, even if the app was closed; one worker at a time |
| Camilo: serialized file access | `FileOfflineStore`: one `Mutex` around every file operation | A draft saved while the screen also reads it never sees a half-written file |
| Samuel, Juan José | Their strategies are tracked in their issues ([#83](https://github.com/cmolina12/UniEat-Android/issues/83) for Juan José) | |

| Storage (Camilo) | Data and scope | Rationale |
|---|---|---|
| **Relational, Room** | [PendingReport.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/PendingReport.kt): `pending_reports` table with the report, its menu version and the time it was observed | A report made in a basement is not lost; it is sent later with the version the student actually saw. Rows survive a process restart ([#69](https://github.com/cmolina12/UniEat-Android/pull/69)) |
| **Preferences, DataStore** (`unieat_settings`) | [PerformancePreferences.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/PerformancePreferences.kt): Rendimiento period (7/28). [ProfileCache.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/ProfileCache.kt): last `GET /me` for the signed-in user id | Small key-value settings. The saved profile keeps the role, the tabs and the role sections when the app is opened offline ([#70](https://github.com/cmolina12/UniEat-Android/pull/70), [#71](https://github.com/cmolina12/UniEat-Android/pull/71)) |
| **Files, app-private JSON** | `PerformanceSnapshots`: last dashboard per role and period. [OfflineStore.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/OfflineStore.kt): last lists and drafts of Publicar, Mis establecimientos and Admin | Larger structured results. Each file is written to a temporary file and moved over the old one (atomic), so a crash never leaves a damaged copy ([#70](https://github.com/cmolina12/UniEat-Android/pull/70), [#72](https://github.com/cmolina12/UniEat-Android/pull/72)) |

Everything is account-scoped and deleted on sign-out. A file that cannot be read (damaged or from an older model)
counts as "nothing saved" instead of crashing.

## 5. Eventual connectivity by feature

| View / scenario | Implemented behavior and recovery | Owner / status |
|---|---|---|
| Today loses network after load | Dated stored feed/catalog; expired/known-closed menus removed; explicit retry/pull refresh; no false online empty-search success | Kevin, #45 integrated; #53 optimization in review |
| Filters change offline | Local catalog checks budget/diet on same dish, time/area/payment where known; keeps server order and identifies copied context; bounded LRU reuses recent local results | Kevin, #45 integrated; #53/#61 optimizations in review |
| Saved menus after offline relaunch | Actor reads relational values; account-scoped saved date; opens saved snapshot; detail refresh remains available | Kevin, #45 integrated |
| Pick for me offline | Uses the same filtered local feed; excludes expired choices and does not invent wait estimates | Kevin, #45 integrated |
| No compatible copy/catalog | Clear update failure and retry; no fabricated results | Kevin, #45 integrated |
| Login / registration | Keeps entered fields, explains connectivity failure and prevents offline submission | #61; no new-user offline authentication |
| Detail and reporting | Reads actual file/initial snapshot without HTTP when no path exists; save/select/arrival/report queue remain available; reconnect refresh is automatic, without inflating BQ-04 | Juan's original storage/queue retained; Kevin's #61 correction; device evidence stays #35/#44 |
| Publish / edit / close | Keeps draft/form/list already loaded; distinguishes an unavailable list from a confirmed empty list; publishing/closing require online verified account; reconnect revalidates account/list | Juan's draft/version rules retained; #52/#61 corrections |
| Profile and establishment requests | Dated account copy restores role-specific navigation after offline relaunch; local reports/bookmarks/sign-out available; request fields/pin retained; geocoding/submission require network | #61; cache does not grant authority |
| Dashboard unavailable | Keeps only the actual downloaded period in memory; no infinite offline spinner; explicit absence of copy; polling pauses/resumes with network | #61 correction; Juan's separate NSCache/detail and panel LRU remain #37 |
| Role changes or approvals without network | Lists already downloaded remain readable; absent list is not an empty list; mutations require server response and verified account; late responses cannot restore another session | #61; original server authorization retained |
| Screen gallery / offline copy / insufficient queue evidence | Navigation remains available with local content; copy state is explicit and missing queue evidence is never presented as zero | #61; contextual warnings inherited by each destination |

The [complete per-screen matrix](https://github.com/k-alvarezr/UniEat---iOS/blob/fix/sprint3-offline-screen-coverage/docs/offline-screens.md)
distinguishes no internet from an unreachable UniEat service and documents local functions and limits.
Every protected screen has contextual feedback, including the report sheet; a shared public health retry is
coalesced across views and needs no user token. Metrics/admin lists are retained in memory, not across process
relaunch. Account forms survive their view/session; only the existing publication draft has file persistence.
There is no automatic offline queue of privileged edits/approvals, and server authorization remains mandatory.

GPS can operate without internet using downloaded coordinates; Maps routing has its own connectivity.
The server remains authority for unknown remote closures, permissions and live ranking. #51 used a local
clock offset; #52 restores monotonic elapsed time without broad clock notifications. The corrected clock
advances from server time with uptime during the process; a cold offline launch estimates elapsed time from
the saved reference/local clock, so copies stay identified until resynchronization.

### Android: eventual connectivity by view (Camilo)

Connectivity is observed with [ConnectivityMonitor](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/network/ConnectivityMonitor.kt): a system network
callback exposed as a `Flow`, which counts as online only a network with **validated** internet (a Wi-Fi without
internet is offline). Every view reacts to it: when the signal returns it reloads by itself and re-enables its
buttons. Each view has its own message and behavior; there is no single generic "no connection" screen.

| View / scenario | Strategy (class 15) | Behavior without signal and recovery | PR |
|---|---|---|---|
| Feed and Elige por mí, signal lost after loading | Network falling back to cache; cached on network response | The last feed for those filters is shown with "Sin conexión · menús guardados a las HH:MM"; expired menus are removed using the server clock | Sprint 2, [#78](https://github.com/cmolina12/UniEat-Android/pull/78) |
| Menu detail and location card | Cache then network (recent details, see §6); network falling back to cache (menu taken from the saved feed) | The menu is shown from the saved copy with its save time; the address, entrance description and GPS walking distance work offline. A closed or expired menu is never shown again | [#34](https://github.com/cmolina12/UniEat-Android/pull/34), [#76](https://github.com/cmolina12/UniEat-Android/pull/76) |
| Report sheet, including "No encontré el local" | Queued write (Room + WorkManager) | The report is accepted and the student is told it will be sent; the detail shows "N reporte(s) esperando señal". Sent automatically when the signal returns | [#69](https://github.com/cmolina12/UniEat-Android/pull/69) |
| Rendimiento (BQ-05, BQ-10) | Network falling back to cache; cached on network response | Last result for that role and period with "datos guardados a las HH:MM"; without a copy, an explicit message instead of an endless spinner | [#70](https://github.com/cmolina12/UniEat-Android/pull/70) |
| Perfil and the app tabs, cold start offline | Cache (last `GET /me`) | Role, tabs and the admin/restaurant sections open; actions that need the server are disabled in gray with the reason | [#71](https://github.com/cmolina12/UniEat-Android/pull/71), [#73](https://github.com/cmolina12/UniEat-Android/pull/73), [#74](https://github.com/cmolina12/UniEat-Android/pull/74) |
| Publicar | Saved lists + draft on disk; publish/close are **network only** | The form is saved while typing (debounced) and restored; the buttons explain that publishing needs signal. A publication creates a new version, so sending it hours later could overwrite a newer one (anti-pattern of delayed conflicting writes) | [#72](https://github.com/cmolina12/UniEat-Android/pull/72), [#77](https://github.com/cmolina12/UniEat-Android/pull/77) |
| Mis establecimientos | Saved list + request draft with its pin; send is **network only** | The request and the pin are kept; "Buscar dirección" points to the GPS, which works offline | [#72](https://github.com/cmolina12/UniEat-Android/pull/72), [#74](https://github.com/cmolina12/UniEat-Android/pull/74) |
| Admin (requests, roles) | Saved lists; approve and change role are **network only** | Lists are readable with their save time; a missing list is not shown as an empty list. Privileged changes require a fresh server answer | [#72](https://github.com/cmolina12/UniEat-Android/pull/72) |
| Login | Network only | The typed fields are kept and the message says that signing in needs internet | Sprint 2 |
| Sign-out offline | Local clean-up | All saved copies, drafts and the queue are deleted even without signal | [#72](https://github.com/cmolina12/UniEat-Android/pull/72) |

#### Basement, elevator and Q-building scenarios

| Test | What happens in UniEat Android |
|---|---|
| **Basement** (no signal at all, cold start) | Profile and tabs from DataStore; feed, detail, Rendimiento and the restaurant/admin lists from their saved copies with their time; reports queued |
| **Elevator** (signal lost during or after a load) | During a load, the request fails or times out and the view falls back to its saved copy. After a load, the feed, the detail and Rendimiento switch to the copy saved when the data arrived, so the "Sin conexión · guardado a las HH:MM" notice appears at once ([#87](https://github.com/cmolina12/UniEat-Android/pull/87)). When the signal returns the view reloads by itself and queued reports are sent |
| **Q building** (weak, slow signal) | A dead link fails fast: connect 5 s, silence between packets 8 s. A slow answer may take up to 30 s ([ApiClient.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/remote/ApiClient.kt)). While a request is pending, the feed, the detail and Rendimiento already show the saved copy with "Actualizando… · mientras tanto, menús guardados a las HH:MM" instead of a spinner ([#78](https://github.com/cmolina12/UniEat-Android/pull/78)). The first version capped the whole request at 10 s; on the emulator's EDGE profile the 15 KB feed was still downloading at 10 s and always ended as "Sin conexión", so the ceiling became 30 s ([#88](https://github.com/cmolina12/UniEat-Android/pull/88)). The same test now loads the fresh feed in about 18 s, with the saved copy visible meanwhile |

Screenshots (Android emulator, airplane mode or EDGE speed with GPRS delay over cellular, 30 October 2026):

| Basement: cold start | Basement: Rendimiento | Detail offline | Report queued |
|---|---|---|---|
| <img src="assets/sprint3-android/coldstart-feed-offline.jpg" width="200" alt="Feed opened offline with the saved copy and its time"> | <img src="assets/sprint3-android/coldstart-rendimiento-offline.jpg" width="200" alt="Rendimiento opened offline with the saved data and its time"> | <img src="assets/sprint3-android/detail-offline.jpg" width="200" alt="Menu detail offline from the saved copy"> | <img src="assets/sprint3-android/report-queued-offline.jpg" width="200" alt="Report sheet: report saved and sent when the signal returns"> |
| Role tabs restored from DataStore; "menús guardados a las HH:MM" | "datos guardados a las HH:MM · se actualizan al volver la señal" | "menú guardado a las HH:MM · puede haber cambiado" | "No encontré el local" accepted offline and kept in Room |

| Pending reports | Perfil (restaurant) | Publicar | Admin: requests and roles |
|---|---|---|---|
| <img src="assets/sprint3-android/detail-pending-reports.jpg" width="200" alt="Detail showing one report waiting for signal"> | <img src="assets/sprint3-android/perfil-offline.jpg" width="200" alt="Profile offline with role and establishments"> | <img src="assets/sprint3-android/publicar-offline.jpg" width="200" alt="Publish form offline with draft notice"> | <img src="assets/sprint3-android/admin-offline-roles.jpg" width="200" alt="Admin lists offline with disabled actions"> |
| "1 reporte esperando señal" | Saved establishments; request kept as draft | Draft kept on disk; publish and close need signal | Lists readable; approve and "Hacer admin" disabled |

| Elevator: feed | Elevator: detail | Elevator: Rendimiento | Q building: while loading |
|---|---|---|---|
| <img src="assets/sprint3-android/elevator-feed.jpg" width="200" alt="Feed after the signal dropped, with saved-copy notice"> | <img src="assets/sprint3-android/elevator-detail.jpg" width="200" alt="Detail after the signal dropped, with saved-copy notice"> | <img src="assets/sprint3-android/elevator-rendimiento.jpg" width="200" alt="Rendimiento after the signal dropped, with saved-copy notice"> | <img src="assets/sprint3-android/q-building-actualizando.jpg" width="200" alt="Feed on EDGE showing the saved copy while updating"> |
| Signal lost after loading | Signal lost after loading | Signal lost after loading | "Actualizando… · mientras tanto, menús guardados a las HH:MM" |

The feed, filter and recommendation views of Juan José and the login/profile views of Samuel keep the Sprint 2
behavior listed above; their Sprint 3 connectivity work is tracked in [#85](https://github.com/cmolina12/UniEat-Android/issues/85) and [#46](https://github.com/cmolina12/UniEat-Android/issues/46).

## 6. Caching policies

| Cache / owner | Parameters and invalidation | Justification |
|---|---|---|
| Feed NSCache / Kevin | User + normalized filters; TTL 30 s; countLimit 12; encoded JSON cost target 4 MiB; clear on account change; forced refresh bypasses it | Fast back navigation without stale filters or cross-user JSON; NSCache may evict earlier |
| Offline-filter LRU / Kevin, #61 | Dictionary + double-linked list, four recent filter results; TTL 30 s, maximum encoded entry 1 MiB; expires at earlier publication/validity/queue boundary; clears with account/catalog/publication changes and clock rollback | O(1) lookup/promotion/removal; filtering/encoding remain O(n). Reuses offline catalog computations without duplicating images or Juan's panel cache; encoded limits are not measured RAM |
| Kingfisher 8.14.0 / Kevin, #53 | One active cache: 50 MiB / 100 images in memory, 50 MiB / seven days on disk; shared 720 × 480 processor; per-URL work bounded at four | Views read cache only; view/group requests share a network route and do not store another original |
| Image upgrade / Kevin, #53 | Import legacy JPEGs and previous Kingfisher files even offline; remove old file only after new disk copy is confirmed | Preserve existing photos; unused legacy files occupy space until migrated/expired, so the active limit is not an immediate total-storage guarantee |
| Durable feed / Kevin | Account/filter snapshots, capped count, freshness date and validity checks | Recovery across process launches; not presented as live data |
| Detail NSCache and panel LRU / Juan | Parameters and evidence to be supplied in #37 | Separate responsibility; not claimed complete by Kevin's cache implementation |

Authenticated API responses use an ephemeral transport without URLCache; application cache keys supply the
identity/filter boundary. Public photos can share cache across accounts. Memory, latency and energy parameters
are initial policies; device measurements have not been performed.
In #53, rows retain identity and exposure tasks change with analytical context. Compatible snapshots remain
visible during refresh, including valid empty results; disk is read when recovery is needed. Server results
render before persistence. Catalog freshness survives relaunch, unfiltered feed responses are reused, and
catalog warm-up does not download all photos. Publishing invalidates memory/catalog freshness.

### Android caching policies (Camilo)

| Cache | Parameters and invalidation | Justification |
|---|---|---|
| **Coil** image cache | Memory and disk cache of the library for establishment photos in the feed and the detail | Photos are the heaviest content; scrolling back or opening the detail does not download them again ([#64](https://github.com/cmolina12/UniEat-Android/pull/64)) |
| **`LruCache`** ([MenuDetailCache](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/cache/MenuDetailCache.kt)) | `androidx.collection.LruCache<String, Entry>`, up to **20** menu details, key = menu id. A menu that returns 410 (closed/expired) is removed; cleared on sign-out | A student compares a few menus going back and forth. 20 details are far below 1 MB and cover one lunch decision. LRU keeps the ones being compared and evicts the oldest. Access is synchronized, so it is safe from any coroutine ([#76](https://github.com/cmolina12/UniEat-Android/pull/76)) |
| **`SparseArrayCompat`** in [PerformanceViewModel](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/ui/performance/PerformanceViewModel.kt) | Int key = period in days (7 or 28), value = last dashboard for that period; replaced on every successful load | Int keys without autoboxing and two entries at most, so a `HashMap<Integer, …>` would waste memory. Switching back to a period is instant ([#76](https://github.com/cmolina12/UniEat-Android/pull/76)) |

The disk copies of §4 (feed, Rendimiento, lists) survive a process restart; the in-memory caches above only make
the current session faster and are never presented as live data.

## 7. Verification and evidence register

Backend `bb7bd6d` passed **37 domain tests, 6 dashboard-script race tests, 26 API tests and 32 pgTAP assertions**
([CI run](https://github.com/EstebanRojas01/UniEat---iOS-Back/actions/runs/41029192864)). It skips redundant
quota reads on identified retries, parallelizes independent lookups after quota checks and prevents late
dashboard responses/token renewals from restoring a previous period/session. No SQL/BQ definitions changed.
The deployed revision `e269969` passed the same complete suite after pinning its dependency
([deployment CI](https://github.com/EstebanRojas01/UniEat---iOS-Back/actions/runs/41057175825)).
The BQ-08 fixtures are synthetic, transaction-rolled-back tests; they are not user evidence.

The shared Supabase project was checked after deployment: **17 remote HTTP checks passed**, including
real Auth sign-in, automatic feed/detail, JWT rejection, role enforcement and BQ-08 consent/platform validation.
The temporary diagnostic identity was removed. SQL checks verified RLS, private RPC grants, stable retries,
report timestamp preservation and suppressed empty-pilot rates; probe assignments were rolled back.
Existing profile/menu/report/event counts were preserved. Juan's two demo cron jobs remain active and
their latest runs succeeded. No invalid public indexes or public tables without RLS were found.
There are zero pilot assignments; this is deployment evidence, not an efficacy result.
iOS #52 (`496d67d`) passed **12 core tests, simulator build and 37 application XCTest tests**
([CI run](https://github.com/k-alvarezr/UniEat---iOS/actions/runs/41030639676)), including monotonic/cold
clock, session cleanup, late writes, draft durability, partial event acknowledgements and prior regressions.
iOS #53 (`80fcf09`) passed **12 core tests, simulator build and 45 application XCTest tests**
([CI run](https://github.com/k-alvarezr/UniEat---iOS/actions/runs/41053353103)), including shared/bounded
image work, offline migration from both image stores, legacy unfiltered snapshots, catalog freshness,
stable exposure context and the previous integrity regressions. Both #52/#53 are ready for review;
[latest #53 checks](https://github.com/k-alvarezr/UniEat---iOS/pull/53/checks) remain authoritative if commits change.

iOS #61 code revision `d3788d9` passed **12 core tests, simulator build and 65 application XCTest tests,
with zero failures** ([CI run](https://github.com/k-alvarezr/UniEat---iOS/actions/runs/41067140778)).
This includes 17 connectivity/screen regressions and three LRU tests: cached identity without elevated
authority, service/path distinction, cancelled/old requests, shared public probe, unavailable metrics/list,
physical reconnection, offline detail and temporal cache boundaries. Subsequent documentation-only commits
do not change that code; [current #61 checks](https://github.com/k-alvarezr/UniEat---iOS/pull/61/checks)
show the current HEAD result. Automated simulator testing is not physical-device evidence.

Kevin's BQ-08, threading, storage, feed/image caches and four-view offline implementation are present;
final corrections require the front review/integration above. The
[individual implementation audit](https://github.com/k-alvarezr/UniEat---iOS/blob/fix/sprint3-offline-screen-coverage/docs/sprint3-delivery-audit.md)
maps each strategy to its code, decisions and remaining evidence. It also identifies Juan's #29/#37/#43
and backend #15 as his pending work; Kevin's implementation does not complete those requirements for him.

| Required evidence | Who records it | Status / destination |
|---|---|---|
| Real iPhone: online load → save → airplane mode → relaunch → Today/Filters/Saved/Pick for me → reconnect | Kevin | Pending; add screenshots and commit/device/iOS details in #44 and here |
| Real iPhone: detail/report/publish recovery and partner's concurrency/cache strategies | Juan | Pending his remaining tasks and device evidence |
| Cross-review of clock/session/draft/feed/image corrections and iPhone regression matrix | Juan | [#59](https://github.com/k-alvarezr/UniEat---iOS/issues/59), pending authentic results |
| Instruments: cold/warm cache, requests/bytes, disk, memory and UI work | Juan | [#60](https://github.com/k-alvarezr/UniEat---iOS/issues/60), pending measurements; no speedup percentages claimed |
| Real pilot control/treatment and same-period iOS/HTML dashboard | Both | Backend deployed/verified; voluntary participants and real outcomes pending; no efficacy claim yet |
| Readable screenshots for each implemented strategy/view | Each author | Pending real captures; no substitute mockups |
| Six-minute ethics video | Team | Pending recording, accessible link and course-rubric verification |
| Cross-explanation of partner's code | Both | Rehearse actor ownership, TaskGroup, persistence, cache invalidation and per-view failure recovery |
| Bloque Neón repository submission and TA real-device coordination via Teams | Team | Pending human submission; no messages sent by this implementation work |

Record evidence before the deadline and verify link permissions. The PDFs remain the assignment references;
this page documents implementation and outstanding delivery work, not a completed viva voce or submission.
Detailed iOS rationale and review scenarios:
[implementation notes under review](https://github.com/k-alvarezr/UniEat---iOS/blob/fix/sprint3-offline-screen-coverage/docs/sprint3.md).

### Android verification and evidence

All 257 Android JVM unit tests pass after [#87](https://github.com/cmolina12/UniEat-Android/pull/87) and [#88](https://github.com/cmolina12/UniEat-Android/pull/88) (`./gradlew testDebugUnitTest`). They include the offline
store and DataStore round trips, the report queue, offline Profile/Publicar/Admin states, LRU eviction order and
removal on 410, the SparseArray period switch, the outdated-period race, and timeouts treated as offline. The
backend BQ-10 function, endpoint and the demo-menu refresh are covered by the [backend CI](https://github.com/EstebanRojas01/UniEat---iOS-Back/actions).

Camilo's views were tested on the emulator with the student, restaurant and admin accounts (airplane mode, cold
start offline, rotation, process death, mock GPS, denied location permission, sign-out offline); results are in
each PR. The demo menus are renewed by pg_cron ([backend #12](https://github.com/EstebanRojas01/UniEat---iOS-Back/pull/12)) so the catalog stays valid for the TAs.

| Required evidence | Who | Status |
|---|---|---|
| Real Android device run | Team | [#56](https://github.com/cmolina12/UniEat-Android/issues/56), pending |
| Screenshots of the offline scenarios above | Camilo | [#53](https://github.com/cmolina12/UniEat-Android/issues/53), done (§5) |
| APK through Firebase to the 7 TAs and Teams message | Team | [#57](https://github.com/cmolina12/UniEat-Android/issues/57), pending |
| Samuel's and Juan José's BQs and strategies | Each author | [#50](https://github.com/cmolina12/UniEat-Android/issues/50), [#51](https://github.com/cmolina12/UniEat-Android/issues/51), [#79](https://github.com/cmolina12/UniEat-Android/issues/79)–[#86](https://github.com/cmolina12/UniEat-Android/issues/86) |
| Bloque Neón submission | Team | [#58](https://github.com/cmolina12/UniEat-Android/issues/58), pending |
