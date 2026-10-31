# Sprint 3: Implementation, connectivity and analytics

UniEat helps students compare current menus before deciding where to eat near Universidad de los Andes.
This page consolidates the Sprint 3 deliverable: the Sprint 2 feature inventory, new business questions,
eventual connectivity, local storage, concurrency, caching and implementation evidence.
[Sprint 1](../wiki/Sprint-1) contains the original questions and design; [Sprint 2](../wiki/Sprint-2) remains the historical record.

**Implementation snapshot: 30 October 2026.** iOS was checked against `main` at `572559b`, including Juan's
folder/name refactor, caches, unified admin metrics and the dish-removal,
Filters-button and area-filter fixes. **71 application XCTest tests passed on a physical iPhone (iOS 27.2)**; the
last complete simulator CI run (`fb8854e`) also passed 12 core tests. Backend `main` is `245e4e8` (BQ-12), with passing CI. Physical-device
evidence, pilot outcomes and delivery actions are recorded separately; a passing test or a closed issue
does not establish completion of those actions.

| Component | Repository / navigation | Scope of this page |
|---|---|---|
| iOS | [SwiftUI app][ios-repo] · [main snapshot][ios-tree] · [CI][ios-ci] | Kevin David Alvarez Romero and Juan Esteban Rojas Castañeda; implementation verified against source and GitHub history |
| Shared backend | [Supabase service][back-repo] · [CI][back-ci] | Auth, one PostgreSQL database, `api-v1` and the existing analytics dashboard; access to private repository links requires its permissions |
| Android | [Kotlin app](https://github.com/cmolina12/UniEat-Android) | Contributions already published by Camilo, Samuel and Juan José remain in the Android subsections; optional image embeds were removed at Kevin's request, while their files were retained |
| Coordination | [Public iOS Kanban][kanban] · [iOS milestone][ios-milestone] · [backend milestone][back-milestone] | Issues, owners, review and integration history |

### At a glance: iOS Sprint 3 by author

| Author | New Sprint 3 BQ | Concurrency | Local storage | Caching | Connectivity focus |
|---|---|---|---|---|---|
| Kevin | **BQ-08** · Type 3 · wait-indicator pilot (§3) | `withTaskGroup` image prefetch, `@ModelActor` content store (§4) | Relational saved menus, durable feed copies, image files, preferences (§4) | NSCache feed, offline-filter LRU, Kingfisher (§6) | Today, Filters, Saved, Pick for me (§5) |
| Juan Esteban | **BQ-12** · Type 4 · search demand and uncovered gaps (§3) | `async let` account and detail, `Task.detached` file reads, bounded report `TaskGroup` (§4) | SwiftData report outbox, detail/draft files via `FileStore` actor (§4) | Custom LRU for details, NSCache for panels (§6) | Detail, Report, Publish, Rendimiento (§5) |

## Contents

1. [Plan, ownership and integration](#1-plan-ownership-and-integration)
2. [Feature inventory](#2-feature-inventory)
3. [Business questions and analytics](#3-business-questions)
4. [Architecture, threading and local storage](#4-architecture-threading-and-local-storage)
5. [Eventual connectivity by feature](#5-eventual-connectivity-by-feature)
6. [Caching policies](#6-caching-policies)
7. [Verification and evidence register](#7-verification-and-evidence-register)
8. [Ethics video](#8-ethics-video)

## 1. Plan, ownership and integration

**Deadline: 31 October 2026, 05:00 America/Bogota (10:00 UTC).** The written deliverable is this wiki in
the group repository. The repository link must be submitted through Bloque Neón.

### iOS: ownership and current status

| Owner | Sprint 3 implementation | Evidence / remaining work |
|---|---|---|
| Kevin | BQ-08; concurrent feed-image loading and local-content actor; relational saved menus/feed; image files and preferences; NSCache feed, offline-filter LRU and Kingfisher; Today, Filters, Saved and Pick for me offline; cross-screen recovery corrections | Implementation [#30][i30], [#32][i32], [#34][i34], [#36][i36], [#38][i38], [#54-#58][i54] and [#62][i62] integrated/closed. Physical-device walkthrough and delivery remain in [#44][i44]; image uploads are optional. |
| Juan Esteban | BQ-12; detail/account concurrency; SwiftData report outbox; detail/draft files; BQ-04 clarity; detail LRU and panel NSCache; unified admin metrics; detail/report/publish/performance offline; Sprint 3 bug fixes | Implementation [#29][i29], [#31][i31], [#33][i33], [#35][i35] and [#37][i37] closed. BQ-12 in [backend #20][back-pr20] ([backend #19][back-i19]). Cross-review [#59][i59] and Instruments [#60][i60] remain open. |
| Both | Shared architecture, session boundaries, integration and explanation of the partner's strategies | [#39 wiki/oral preparation][i39], [#44 physical evidence/video/delivery][i44]. Individual authorship follows commits and PRs, including shared corrections. |

Issue #36 was closed after integration; its [closing comment][i36-close] records the physical validation follow-up in
#44/the wiki; its image-upload suggestion is not imposed as a separate course requirement. #35 likewise closes code coverage, not the final device demonstration. #37's title preserves the
original plan, but the implemented structures are **LRU for details and NSCache for panels**, as described in §6.

### iOS: integrated changes and feedback corrections

| Integrated PRs | Result and reason |
|---|---|
| [#40][pr40], [#41][pr41], [#42][pr42] | Preserve Juan's storage/concurrency and distribute presentation state across feature ViewModels; introduce the reporting Facade and typed/testable service boundaries. |
| [#45][pr45], [#47][pr47], [#49][pr49], [#51][pr51] | Kevin's Sprint 3 implementation plus Juan's loading-state fix, Spanish comments, reporting and session refinements. A pending refresh is not immediately presented as a connectivity failure. |
| [#52][pr52], [#53][pr53], [#61][pr61] | Session/draft/event durability, stable feed rows, one active image pipeline, account copy and contextual offline behavior across screens. **All three are merged into main.** |
| [#65][pr65], [#71][pr71], [#73][pr73] | Juan's subsequent revision: simpler current clock, common SessionGate implementation, fewer account requests, clear folders/type names and architecture comments. The names/policies below describe this revision. |
| [#72][pr72], [#74][pr74] | Juan's detail LRU and panel NSCache, then a concise BQ-04 validity summary/bar in iOS Rendimiento. BQ-04 remains a Sprint 2 question, not Juan's new Sprint 3 BQ. |
| [#75][pr75], [#78][pr78] | Juan's one question-card format in Rendimiento (BQ-03, BQ-04, BQ-08; general activity only for restaurants). Profile button only on main tabs, no duplicated "saved view" card in Today, report sheet limited to changes. BQ-08's recent-evidence rule remains unchanged. |
| [#77][pr77], [#80][pr80], [#82][pr82] | Bug fixes found on the iPhone: removing a dish no longer crashes Publish (ID-based bindings); the first card's photo no longer covers the Filters button (`contentShape`); choosing an area in Filters is sent with the search ("Todas" option). |
| Backend [#17][back-pr17], [#18][back-pr18], [#20][back-pr20] | BQ-04 percentages and simple analytic reading; BQ-12 aggregation and dashboard section. Migrations and `api-v1` deployed. |

The [public Kanban][kanban] preserves Sprint 2 history and filters Sprint 3 by milestones. Kevin is project
admin and Juan has Write access. Flow: **Backlog → Ready → In progress → In review → Done**. Frontend changes
use PR review; the old #52 → #53 → #61 dependency chain is completed. Backend BQ-08 work used direct commits by team
agreement; Juan's later backend changes (#17, #18, #20) went through issues and squash-merged PRs.
No messages to teaching assistants or submissions are inferred from this documentation update.

### Android: plan and ownership

[Android repository](https://github.com/cmolina12/UniEat-Android) ·
[Sprint 3 milestone](https://github.com/cmolina12/UniEat-Android/milestone/2) ·
[Sprint 3 Kanban](https://github.com/users/cmolina12/projects/3). Each feature is developed on its own branch
and integrated through a pull request; issues carry the owner's name in the title and are assigned to that owner.

| Owner | Android issues |
|---|---|
| Camilo | BQ-10 [#41](https://github.com/cmolina12/UniEat-Android/issues/41) [#42](https://github.com/cmolina12/UniEat-Android/issues/42) [#43](https://github.com/cmolina12/UniEat-Android/issues/43) [#44](https://github.com/cmolina12/UniEat-Android/issues/44) (A/B variant [#38](https://github.com/cmolina12/UniEat-Android/issues/38)–[#40](https://github.com/cmolina12/UniEat-Android/issues/40) dropped, see §3), local storage [#47](https://github.com/cmolina12/UniEat-Android/issues/47), multithreading [#48](https://github.com/cmolina12/UniEat-Android/issues/48), caching [#49](https://github.com/cmolina12/UniEat-Android/issues/49), eventual connectivity in his views [#75](https://github.com/cmolina12/UniEat-Android/issues/75). All closed. |
| Samuel | BQ-13 pilot, upload and backend [#89](https://github.com/cmolina12/UniEat-Android/issues/89), [#90](https://github.com/cmolina12/UniEat-Android/issues/90), [#91](https://github.com/cmolina12/UniEat-Android/issues/91); storage/concurrency/cache/connectivity [#92](https://github.com/cmolina12/UniEat-Android/issues/92)–[#95](https://github.com/cmolina12/UniEat-Android/issues/95). App side implemented in [PR #106](https://github.com/cmolina12/UniEat-Android/pull/106) (48 JVM tests, emulator checks in §7); BQ-13 migration and `api-v1` handler written, integration and deployment in the shared backend pending with Kevin. |
| Juan José | Sprint 3 BQ [#51](https://github.com/cmolina12/UniEat-Android/issues/51), BQ-15 line congestion, replaces BQ-11, [#79](https://github.com/cmolina12/UniEat-Android/issues/79) [#80](https://github.com/cmolina12/UniEat-Android/issues/80), BQ-06 measured wait [#81](https://github.com/cmolina12/UniEat-Android/issues/81), storage [#82](https://github.com/cmolina12/UniEat-Android/issues/82), multithreading [#83](https://github.com/cmolina12/UniEat-Android/issues/83), caching [#84](https://github.com/cmolina12/UniEat-Android/issues/84), connectivity [#85](https://github.com/cmolina12/UniEat-Android/issues/85), wiki [#86](https://github.com/cmolina12/UniEat-Android/issues/86). Open. |
| Team | Strategy inventory [#45](https://github.com/cmolina12/UniEat-Android/issues/45), connectivity in every feature [#46](https://github.com/cmolina12/UniEat-Android/issues/46), wiki [#52](https://github.com/cmolina12/UniEat-Android/issues/52)–[#54](https://github.com/cmolina12/UniEat-Android/issues/54), ethics video [#55](https://github.com/cmolina12/UniEat-Android/issues/55), real device [#56](https://github.com/cmolina12/UniEat-Android/issues/56), Firebase APK [#57](https://github.com/cmolina12/UniEat-Android/issues/57), Bloque Neón [#58](https://github.com/cmolina12/UniEat-Android/issues/58). |

Camilo's Sprint 3 pull requests: [#61](https://github.com/cmolina12/UniEat-Android/pull/61)–[#74](https://github.com/cmolina12/UniEat-Android/pull/74), [#76](https://github.com/cmolina12/UniEat-Android/pull/76), [#77](https://github.com/cmolina12/UniEat-Android/pull/77), [#78](https://github.com/cmolina12/UniEat-Android/pull/78) in Android and [backend #9](https://github.com/EstebanRojas01/UniEat---iOS-Back/pull/9)–[backend #12](https://github.com/EstebanRojas01/UniEat---iOS-Back/pull/12) in the
shared backend. Samuel's Sprint 3 pull request: [#106](https://github.com/cmolina12/UniEat-Android/pull/106) (BQ-13 pilot, storage, concurrency, cache policies, connectivity-aware login).
Juan José's Sprint 3 work is recorded in his issues above. Juan José's measured-wait storage, concurrency, caching and connectivity work is merged into `main` and described in §2, §4, §5 and §6. His Sprint 3 question, BQ-15, is in §3.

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

### iOS: features carried from Sprint 2 and Sprint 3 changes

| Feature / user | Delivered behavior and Sprint 3 change | Implementation |
|---|---|---|
| Sign-in / registration | Supabase Auth, validation and Keychain credentials; preserves fields on connectivity failure; no new-account offline sign-in | [AuthViewModel][src-auth], [SessionStore][src-session] |
| Profile and effective roles | Server `/me` remains authoritative; dated account snapshot restores navigation by UUID offline; remote verification required for privileged changes | [SessionStore][src-session], [Profile][src-profile] |
| Today / BQ-03 | Current server-ranked menus, validity and matching explanations; stable row identity, compatible copy during refresh and dated offline recovery | [FeedView][src-feed-view], [FeedViewModel][src-feed] |
| Budget, diet, time, area and payment filters | API online; compatible local catalog offline; budget/diet constraints must match the same dish and unknown data is explicit. Area now has an explicit "Todas" option, so choosing Centro is sent with the search | [FiltersViewModel][src-filters], [OfflineMenuFiltering][src-filter-rules] |
| Pick for me | Uses the applied feed and filters, including offline options; preserves the server's order rather than inventing a second ranking | [RecommendationViewModel][src-recommend] |
| Saved menus | Account-scoped SwiftData menu/dish relationships, original save date, local removal and recovery after relaunch | [SavedMenusViewModel][src-saved], [local models][src-local-models] |
| Menu detail / BQ-04 | Validity, current version, changes and pending reports; memory/file fallback and current server response; known expired/closed menus restrict actions | [MenuDetailViewModel][src-detail], [MenuDetailService][src-detail-service] |
| Queue indicator / insufficient information | Estimate only with supported evidence (3 students in the last 30 min, or the usual wait for that establishment and time); otherwise no data, never zero. Feed ranking and BQ-08 keep the recent-only rule | [WaitTimeCard][src-wait-card], [WaitIndicatorPilot][src-pilot] |
| Selection and self-reported arrival | Distinct user actions recorded against publication/version; arrival requires a selection; neither action verifies a purchase | [MenuDetailViewModel][src-detail], [EventService][src-events] |
| Community reports | Persist before sending; stable retry ID, observed time, original version and explicit rejection state; student reports do not silently overwrite official publications | [ReportFacade][src-reports], [LocalDatabase][src-database] |
| Publish / edit / close | Restaurant permissions, approved establishment and optimistic `expectedVersion`; durable new-publication draft, late-read protection and feed/catalog invalidation after mutation. Removing one of several dishes no longer crashes the form | [PublishViewModel][src-publish], [PublishService][src-publish-service] |
| Establishment requests | Form and selected pin retained in the view; GPS/geocoding have distinct connectivity needs; sending requires a server response | [EstablishmentViewModel][src-establishment] |
| Admin roles / approvals | Existing server-authorized workflows; downloaded lists remain readable; actions require connection and verified account | [AdminRolesViewModel][src-roles], [AdminApprovalsViewModel][src-approvals] |
| Admin dashboard / restaurant metrics | Shared database-backed analytics; separate 7/28-day cached periods, role scope, dates and explicit empty/unavailable states. One card format per question for the admin (BQ-03, BQ-04, BQ-08: question, one-line answer, one chart); general activity funnel only for restaurants. Full detail in the HTML dashboard | [PerformanceView][src-performance-view], [PerformanceViewModel][src-performance] |
| Voluntary BQ-08 pilot | Profile opt-in, server assignment, coherent control/treatment presentation, eligible events and comparison in the existing dashboard | [WaitIndicatorPilot][src-pilot], §3 |
| Sign-out / expired session | Manual sign-out warns about pending reports and cleans indicated account data; automatic expiration preserves owner-scoped pending work; stale tasks cannot restore another account's presentation | [SessionStore][src-session], [AppContainer][src-container] |

These flows retain the existing permission, ranking, menu-version and queue-evidence rules. Sprint 3 adds
recovery/persistence/measurement around them rather than claiming a new BQ for each technical optimization.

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

Sprint 3 additions and changes by Samuel (login, session, profile and BQ-01 are carried from Sprint 2 and retained):

| Feature | Sprint 3 behavior | PR |
|---|---|---|
| BQ-13 cache pilot in Perfil | Voluntary opt-in card for every role: says what is recorded (load time, connection type, whether a saved copy existed, whether a menu was chosen) and what is not (location, which menu); shows the assigned group; leaving restores the cache at once and deletes unsent visits | [#106](https://github.com/cmolina12/UniEat-Android/pull/106) |
| Two feed cache policies | Participants in `cache_enabled` see the saved copy while the request runs; `online_only` always waits for the server. Ranking, filters and screens are identical | [#106](https://github.com/cmolina12/UniEat-Android/pull/106) |
| One record per visit, uploaded later | Each "Hoy" visit is stored in Room and sent by WorkManager when there is network | [#106](https://github.com/cmolina12/UniEat-Android/pull/106) |
| BQ-13 card in Rendimiento (admin) | Per connection type and "copy existed": visits, median/p95 time to menus, share ended without selection. Without the server it shows this device's visits and says so | [#106](https://github.com/cmolina12/UniEat-Android/pull/106) |
| 24 h TTL for the saved feed | A copy older than one day is no longer shown (menus last 24 h at most) | [#106](https://github.com/cmolina12/UniEat-Android/pull/106) |
| Connectivity-aware login and sign-up | Offline, the button is disabled with a notice before sending; fields are kept; the notice clears when the signal returns | [#106](https://github.com/cmolina12/UniEat-Android/pull/106) |

Feed, filters, recommendation and BQ-06 (Juan José) are carried from Sprint 2; his Sprint 3 changes are tracked in his issues in §1.

Sprint 3 additions by Juan José:

| Feature | Sprint 3 behavior | Issue |
|---|---|---|
| BQ-06 measured wait | After "Sí, llegué" the arrival time is saved. While it is fresh (45 min) the detail shows "Ya me atendieron"; tapping it computes the wait in whole minutes (1–45, anything outside is discarded) and stores it as a pending report | [#81](https://github.com/cmolina12/UniEat-Android/issues/81) |
| Pending wait report | The measurement is sent as a `long_line` report with `observedWaitMinutes` right after the tap, and again each time a menu detail opens until it goes through. With signal the student sees "Tu medición de espera se envió"; without signal, "Sin señal: tu medición quedó guardada y se enviará al abrir un menú con conexión" | [#85](https://github.com/cmolina12/UniEat-Android/issues/85) |
| "Elige por mí" pick cache | The option already chosen for a position is reused instead of sorting the list again | [#84](https://github.com/cmolina12/UniEat-Android/issues/84) |
| "Menor fila" offline notice | In "Elige por mí", when the saved copy is shown offline and no menu in it has recent wait data, "Menor fila" says "Sin conexión y sin datos de fila recientes en esta copia: te mostramos el orden normal", because without evidence it falls back to the backend order | [#85](https://github.com/cmolina12/UniEat-Android/issues/85) |
| Wait history | Each finished measurement is also stored in Room (`wait_history.db`), and each report that reached the server is appended to a local log file. All of it is cleared on sign-out | [#82](https://github.com/cmolina12/UniEat-Android/issues/82) |
| BQ-15 card in Rendimiento (admin) | Longest lines by campus area and price range, from the current feed (§3) | [#79](https://github.com/cmolina12/UniEat-Android/issues/79), [#80](https://github.com/cmolina12/UniEat-Android/issues/80) |

## 3. Business questions

### iOS: question, author, type and rationale

The identifiers and original questions come from [Sprint 1 §6](../wiki/Sprint-1#6-business-questions).
Each student's new question is distinct from their Sprint 2 question.

| BQ | Author / type | Answer, relevance and status |
|---|---|---|
| BQ-03: Relevant Menus for the Current Student | Kevin / Type 2 / Sprint 2 | Ranked valid menus for budget, diet, area and available time. Retained in the feed; automatic catalog warm-up is excluded from user-search counts. |
| BQ-04: Publication Validity and Reported Changes | Juan / Type 2 / Sprint 2 | Validity/version/report notices before a student travels (answered in the detail). The dashboard now adds an analytic reading: which validity state the menus students open are in (active / expiring / no longer available). Not counted as the new BQ. |
| **BQ-08: Waiting-Time Indicator Evaluation** | **Kevin / Type 3 / Sprint 3** | Does displaying a wait indicator reduce selections followed within ten minutes by a long-line complaint or another-establishment selection, compared with no indicator? Evaluates whether to keep/redesign the feature; connects to PAS-06 and students' limited breaks. **Implemented in app, API, SQL and shared dashboard; real pilot outcomes not established here.** |
| **BQ-12: Gaps in Published Offerings** | **Juan / Type 4 / Sprint 3** | Which combinations of area, time of day, budget, diet and payment method do students search for, and in which do they find no menu? Aggregated demand that restaurants and vendors near campus can use to decide what, where and when to publish. **Implemented in API, SQL and the shared dashboard from the searches the apps already send.** |

BQ-12 is Type 4 because its value is for businesses outside the app: it shows uncovered demand to restaurants and
vendors, not a decision about a UniEat feature. Sprint 1 grouped by food category; the apps do not search by category,
so diet is used instead. The original BQ-07 (positive confirmations) was not implemented; BQ-12 replaces it as Juan's
Sprint 3 question and keeps the Sprint 1 identifier and type.

### BQ-08 pipeline and definitions

```mermaid
flowchart TD
    Consent[Voluntary opt-in in Profile] --> Assign[Server assigns control or treatment]
    Assign --> UI[App records live exposure and selection]
    UI --> Sync[Local queue and authenticated API]
    Report[Report with original observedAt] --> Sync
    Assign --> DB[(Shared PostgreSQL database)]
    Sync --> DB
    DB --> SQL[bq08_snapshot: complete 10-minute follow-up]
    SQL --> Dash[Existing iOS and HTML dashboard]
```

1. **Participation and assignment.** Student iOS accounts opt in from Profile and can withdraw. The server
   assigns control/treatment randomly and keeps that assignment for user/session/experiment. Retrying does
   not select another variant. Failure to assign leaves the normal app usable without claiming pilot observations.
2. **Presentation.** Control hides the queue indicator and queue fragments in explanations; treatment shows
   it when evidence is available. Both groups keep the same ranking. The pilot evaluates the effect of showing
   the indicator; it does not by itself validate the accuracy of the waiting-time estimator.
3. **Eligible initial selection.** A recorded `feed_impression` must have live source, available queue evidence,
   coherent variant/visibility and matching assignment/user/session. The first eligible selection per assigned
   session needs a prior impression of the same publication/version. Offline copies and unsupported indicators
   do not enter this initial-selection cohort.
4. **Follow-up.** Observe the same iOS user in `(initial selection, initial selection + 10 minutes]`. Outcome
   means an explicit `long_line` complaint with no numeric observed wait, or selection of a different establishment.
   A numeric wait observation is not a complaint; another dish at the same establishment is not a switch.
   If both outcomes occur, the initial selection counts once.
5. **Rate and period.** For each variant: `combined outcomes / initial selections with a complete 10-minute window`.
   Incomplete follow-ups are listed separately. The dashboard aggregates 7 or 28 days, shows denominators and
   requires five complete selections per variant before displaying the comparison. Difference is treatment
   minus control, in percentage points. Five is a display threshold, not proof of statistical significance.

The database joins `experiment_assignments`, `interaction_events` and `community_reports`. Reports retain
their original observation time when uploaded late, so aggregates may be revised. `POST /experiments/bq08/assignment`,
`POST /events/batch` and `GET /admin/dashboard?days=7|28` connect the app and the **same database-backed dashboard**;
no manual file import or separate experiment database is used. JWT ownership, assignment coherence, RLS and
restricted RPC execution protect these operations. The platform header is not an authentication credential.

Voluntary enrollment, repeated users, effects between sessions and unobserved complaints limit causal
interpretation. Selection is not purchase; no complaint is not verified satisfaction. Test fixtures are
not participant results. [Backend contract and definitions][back-bq08].

### BQ-12 pipeline and definitions

```mermaid
flowchart TD
    Search[Student searches Today or applies Filters] --> API[GET /feed with area, budget, diet, time, payment]
    API --> Q[(feed_queries: filters, valid results, time)]
    Q --> SQL[bq12_snapshot: group and count]
    SQL --> Dash[GET /admin/dashboard -> BQ-12 section in the HTML dashboard]
```

1. **Event.** Every feed search the server answers is stored in `feed_queries` with its filters and the number of
   valid menus it returned, from iOS and Android. Automatic catalog refreshes (`refresh=auto`) are not stored, so only
   real searches count. No new app event was needed.
2. **Grouping.** `bq12_snapshot(p_days)` (7 or 28 days) groups each answered search by area, time of day in
   America/Bogota (morning before 11, lunch 11–15, afternoon 15–18, evening), budget range and diet. An empty filter
   is shown as "Any area", "No limit" or "Any payment".
3. **Answer.** For each combination: searches and searches with no valid menu. A combination needs at least
   **3 searches** before it is shown as a gap with its share. The dashboard shows the biggest gaps first (the
   opportunity), then the most searched combinations (where demand is).
4. **Visualization.** BQ-12 section in the same HTML dashboard, refreshed every 3 seconds; private RPC, admin only.

To demonstrate it, search from the app for a combination nobody offers (for example Norte, vegan, $10.000) three
times; it appears as a gap in the dashboard. [Backend contract][back-api].

### Android business questions

| BQ | Author / type | Rationale and status |
|---|---|---|
| **BQ-10: Entrance Information Presentation** | Camilo / **Type 3** (feature analysis), [Sprint 1 §6.3](../wiki/Sprint-1#bq-10--entrance-information-presentation) | Do establishments with complete location references (pin, photo and entrance description) get more reported arrivals and fewer "couldn't find it" reports than establishments missing at least one? It evaluates whether the location card (BQ-05, Sprint 2) actually helps students reach the place. **Implemented end to end.** |
| **BQ-13: Connectivity and Cache Evaluation** | Samuel / Type 5 (Type*, combining Types 1 and 3), [Sprint 1](../wiki/Sprint-1#bq-13--connectivity-and-cache-evaluation) | Compare feed-rendering time and sessions without selection between cache-enabled and online-only variants under comparable connections; supports the decision to keep or revise the local feed cache. Type 1 because it diagnoses feed loading (continues BQ-01, Samuel's Sprint 2 question); Type 3 because the answer decides a feature. **Implemented in the app ([#106](https://github.com/cmolina12/UniEat-Android/pull/106)); backend migration and endpoint written, deployment pending.** No pilot results are claimed. |
| **BQ-15: Current Line Congestion by Area and Price Range** | Juan José / Type 4, replaces BQ-11 ([Sprint 1 §6.4](../wiki/Sprint-1#bq-11--attention-by-food-category-and-price-range)) | Right now, which combinations of campus area and price range have the longest lines? It is meant for food businesses outside the app deciding where to open a stand, add staff or offer quick options. **Implemented in the app (Rendimiento, admin) over the current feed; no history.** Tracked in [#51](https://github.com/cmolina12/UniEat-Android/issues/51), [#79](https://github.com/cmolina12/UniEat-Android/issues/79), [#80](https://github.com/cmolina12/UniEat-Android/issues/80). |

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

#### BQ-13 pipeline and definitions (Samuel)

**Question** ([Sprint 1 §6.5](../wiki/Sprint-1#65-type-5-type--combined-questions), origin PAS-09): *In a controlled pilot,
how do feed-rendering time and the share of sessions ending without a menu selection differ between cache-enabled and
online-only variants under comparable connection conditions?* The cache costs storage, code and the risk of stale data;
BQ-01 shows where the feed is slow, BQ-13 shows whether the cache changes the outcome the app exists for: choosing a menu.

```mermaid
flowchart LR
    P[Perfil: opt-in] --> E[(DataStore<br/>cache_pilot_user_id)]
    E --> V["md5 bit of user id<br/>50/50, stable"]
    V --> S{FeedCachePolicy}
    S -- cache_enabled --> C[CacheThenNetwork]
    S -- online_only --> N[NetworkOnly]
    C & N --> F[FeedScreen draws menus]
    F --> R["CachePilot (Mutex)"]
    D[Detail: Elegir este menú] -- PilotEventTracker --> R
    R --> DB[(Room<br/>cache_pilot_sessions)]
    DB --> W[WorkManager, network required]
    W --> API[POST /telemetry/cache-pilot]
    API --> T[(PostgreSQL)]
    T --> G[GET /telemetry/cache-pilot/summary]
    G --> CARD[BQ-13 card in Rendimiento]
    DB -. server unreachable .-> CARD
```

1. **Consent and assignment.** Opt-in from Perfil ([CachePilotSection.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/ui/profile/CachePilotSection.kt)).
   The group is the lowest bit of `md5("bq13-v1:" + userId)` ([CachePilot.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/pilot/CachePilot.kt)):
   50/50, it cannot be re-rolled by leaving and re-joining, and the server recomputes it (`cache_pilot_variant`) to reject a
   visit that claims the other group.
2. **Only the cache use differs.** Both groups save the feed and get the same ranking, filters and screens. Online-only
   always waits for the server and, offline, sees a message naming the group and how to leave.
3. **Unit: a visit.** From the first "Hoy" load until 30 minutes without feed activity or events, the next launch, a group
   change or leaving. Only ended visits count. Recorded on the first load: connection type, copy available and its age,
   time until menus are on screen and their source (cache/network), time until fresh menus, outcome
   (`network`, `cache_only`, `failure`, `abandoned`) and whether "Elegir este menú" was tapped during the visit.
4. **Storage and upload.** Visits live in Room; WorkManager sends ended visits in batches of 100 to
   `POST /telemetry/cache-pilot` when there is network. `session_id` is the primary key, so a retried upload is not counted twice.
5. **Aggregation.** `cache_pilot_summary(p_days)` (7 or 28) compares groups only inside the same connection type and
   "copy existed" condition: visits, visits that saw menus, median and p95 time to menus (`percentile_disc`, same nearest-rank
   rule as the app's local report), visits ended without selection, shown as a share from **5 visits per group**.
6. **Visualization.** BQ-13 card in Android Rendimiento (admin only, fifth parallel request). Until the backend is deployed,
   or without the server, the card computes the same report from this device's visits and labels it "Solo este dispositivo".

Five visits is a display threshold, not significance. Volunteers are not a random sample of students, a selection is not a
purchase, and an online-only participant may leave the pilot when offline. Walkthrough of every file:
[docs/sprint3-samuel.md](https://github.com/cmolina12/UniEat-Android/blob/main/docs/sprint3-samuel.md).

#### BQ-15 pipeline and definitions (Juan José)

**Question** (origin PAS-06): *Right now, which combinations of campus area and price range have the longest lines,
based on the recent median wait or the usual wait for this hour?* A long line means demand above what the place can
serve at that moment, not sales. The card also shows how many menus have line data in each group, so a group with one
menu is not read as a trend.

BQ-15 replaces BQ-11 (attention by food category and price range). Dishes have no category in the database, so BQ-11
could not be answered. BQ-15 keeps the Type 4 audience and the price range and uses the wait data students already report.
With BQ-12 the project keeps two Type 4 questions.

```mermaid
flowchart TD
    Tap["Detail: Ya me atendieron"] --> Rep["POST /reports, long_line + observedWaitMinutes"]
    Rep --> CR[(community_reports)]
    CR --> SQL["wait_estimate: recent median and usual wait per menu"]
    SQL --> Feed["GET /feed?refresh=auto, no filters"]
    Feed --> App["lineCongestion(): group by area and price range in the app"]
    App --> Card[BQ-15 card in Rendimiento, admin]
```

1. **Event.** "Ya me atendieron" sends the measured minutes as a `long_line` report with `observedWaitMinutes`
   (§2, §5). It is stored in `community_reports` with its observed time.
2. **Wait per menu, in PostgreSQL.** `wait_estimate` returns `waitMinutes`, the median of recent reports (3 or more in the
   last 30 minutes), or, when there are fewer, `waitHistoricalMinutes`: the median for the same weekday within 30 minutes of
   this hour over the last 28 days, with at least 3 samples.
3. **Grouping, in the app.** Rendimiento asks `GET /feed?refresh=auto` with no filters; `refresh=auto` keeps this request out
   of the BQ-03 and BQ-12 search counts. [LineCongestion.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/ui/performance/LineCongestion.kt) skips closed or expired
   menus and menus with no wait value, takes the recent median when there is evidence and otherwise the usual wait, and puts
   each menu in its area and price range (up to $15.000, $15.001–25.000, $25.001–35.000, more than $35.000). For each group it
   counts the menus and averages the wait, rounded; groups are sorted from the longest average.
4. **Visualization.** BQ-15 card in Android Rendimiento, admin only, requested in parallel with the other cards. If it fails,
   the rest of the dashboard still loads. It is not saved in the offline copy, so without signal the card does not appear.

The median per menu is computed by PostgreSQL; the grouping by area and price is done by the app over the feed of that moment.
It is a snapshot of the present with no history. For a business deciding where to open a stand, a 28-day aggregation in SQL
would be better; that is pending because it cannot be deployed now. The average mixes recent medians with usual waits and is an
average of medians. The usual wait includes demonstration reports marked `[demo-bq07]` (§7), which are not real observations.
No results are claimed.

## 4. Architecture, threading and local storage

### iOS: current architecture and organization

```mermaid
flowchart TD
    Root[AppContainer composes and injects] --> VM[Feature ViewModels]
    Views[SwiftUI Views] --> VM
    VM --> Shared[Session / connectivity / applied feed]
    VM --> Core[UniEatCore domain decisions]
    VM --> Services[Account / detail / publish / events / ReportFacade]
    Services --> API[Typed APIClient]
    API --> Back[Supabase Auth / api-v1 / PostgreSQL]
    VM --> Content[LocalContentService / ModelActor]
    Content --> DB[One SwiftData ModelContainer]
    Services --> DB
    Services --> Files[FileStore actor]
    VM --> Cache[Purpose-specific memory and image caches]
```

| Layer / pattern | Responsibility and reason |
|---|---|
| MVVM | Views render and send actions; each feature ViewModel owns presentation state/actions. Details/report forms have their own instances. A stateless card/label need not have its own ViewModel. |
| Composition | [AppContainer][src-container] constructs dependencies and keeps selected-tab navigation; it is not a giant screen ViewModel. Former names `AppStore` / `ReportingFacade` are now `AppContainer` / `ReportFacade`. |
| Domain models | `Packages/UniEatCore` has shared entities such as `DailyMenu`, `MenuDish`, `FeedFilters` and `Profile`, plus validity/filter decisions. Models represent domain data, not one duplicate entity per view. Drafts represent their form; SwiftData models represent persistence. |
| Facade | [ReportFacade][src-reports] coordinates queue, session, request, retry and acknowledgement so forms do not implement that protocol themselves. |
| Observer | `ObservableObject`, `@Published` and `FeatureViewModel` subscriptions propagate session/feed/connectivity changes from their owners, avoiding divergent copies. |
| Typed transport / injection | `APIRequesting`, `SessionAuthenticating` and `ReportOutbox` support isolated tests. Injection is a composition technique, not an additional claimed GoF pattern. Backend `rank-v1` remains the ranking Strategy. |
| Folders | `App/`, `Network/`, `Storage/`, `Cache/`, `Services/`, `Features/<screen>/`; `Features/Shared/` holds navigation and connection UI. [Current architecture notes][ios-architecture]. |

### iOS: concurrency, scopes and results

| Owner / strategy | Where and how | Why / boundaries |
|---|---|---|
| Kevin: structured child tasks | [FeedImageStore][src-images] actor prefetches with `withTaskGroup`, at most four child downloads; a per-URL coordinator also bounds shared requests across consumers | Overlap independent image I/O without an unbounded group. Results are consumed as tasks finish; cancellation and consumer sharing avoid unnecessary duplicate work. |
| Kevin: persistence actor | [LocalContentService][src-content] creates [LocalContentStore][src-content-store], a `@ModelActor` with its own context over the same container, away from MainActor | Serialize relational I/O; return Codable/Sendable values instead of moving mutable SwiftData objects across actors. UI state remains on MainActor. |
| Juan: independent account requests | [SessionStore.refreshAccount][src-session] uses `async let` for `/me` and `/establishments/mine` and awaits both | Independent requests overlap; user/generation is checked before applying results. One failure does not authorize a partial account. |
| Juan: detail cache plus network | [MenuDetailViewModel][src-detail] starts cached detail and network via `async let`; [MenuDetailService][src-detail-service] reads/decodes saved data using utility work and first checks its memory LRU | Display a copy while awaiting current data; preserve structured task scope/cancellation. No path means local-only loading rather than waiting for a timeout. |
| Juan: draft/file I/O | [PublishService][src-publish-service] retains utility background draft loading; [FileStore][src-files] is a serial I/O actor | A delayed read does not overwrite a form already edited. Atomic writes and revision ordering protect the new-publication draft. |
| Shared reporting | [ReportFacade][src-reports] sends pending value snapshots with a bounded TaskGroup, up to four requests; persistence/acknowledgement stays with its owning actor | Network waits suspend tasks; SwiftData objects do not cross executors. Temporary failure retains pending rows and stops adding more work. |

`@MainActor` protects presentation, not all disk/decoding work. `SessionGate` is a common lock-protected
implementation used by file/content stores: generation checks reject late writes after sign-out. ViewModels
also reject late user/request/filter responses. Demonstrating these scopes, results and the partner's code
is part of the individual viva voce; API usage alone is not a benchmark of physical parallel execution.

### iOS: storage, lifetime and isolation

| Owner / strategy | Data and location | Justification and lifetime |
|---|---|---|
| Juan: relational reports | `MenuSnapshot` → `PendingReport` in [LocalDatabase][src-database], SwiftData | Durable outbox with menu/version, UUID, observed time and rejection reason; new reports are persisted before the UI claims they are pending. |
| Kevin: relational saved content | `SavedMenu` → `SavedDish`, inverse/cascade, unique user/menu key in [LocalContentModels][src-local-models] | Queryable account-scoped bookmarks with ordered dishes; preserved after relaunch. Reuses the existing container rather than replacing Juan's outbox. |
| Kevin: durable feed | `FeedCacheRecord` stores fetched date and JSON payload for up to 24 filter snapshots plus an unfiltered catalog per account | Exact-copy recovery or local filtering after relaunch; entire snapshots are read together, so JSON is a payload rather than a fabricated fully normalized schema. |
| Juan: local files | Detail JSON in Caches; new-publication draft in Application Support, via [FileStore][src-files] | Detail is recoverable and may be purged by the OS; the draft is user work. Writes are atomic/protected and account-scoped; debounce is 400 ms plus lifecycle flush. |
| Kevin: image files | One active processed Kingfisher disk cache, with legacy import on use | Offline photos without a second active download/store. Public photos can be reused across accounts; Caches is not guaranteed durable user storage. |
| Preferences / credentials | [UserDefaultsStore][src-defaults]: filters, per-user pilot participation/events and dated account snapshot; Supabase credentials in Keychain | Small account settings/pending event values, separated from relational data and images. No tokens in UserDefaults. |

Migration from the earlier saved-menu preferences is duplicate-safe and commits before deleting the old key.
Tests open the prior report schema and add saved content without dropping reports. A store that fails to open
is preserved and the UI reports the problem; no false “saved” success or database reset is used to hide it.

Manual sign-out captures the departing identity, attempts pending submission, warns where applicable,
invalidates the session and waits for cleanup. It removes the indicated report/feed/detail/draft/event/account
copies while bookmarks remain. Automatic session expiry keeps owner-scoped pending work. Cleanup errors
remain visible; another account cannot receive late results from the previous session.

**Current clock policy:** [ServerClock][src-clock] uses device wall time plus the offset from the latest server
response. It does not publish broad UI changes or persist the old clock anchor. A cold offline launch uses
device time until another response; offline copies remain labeled. The previous monotonic-clock design in
historical #52 is not the current implementation. This policy is not a guarantee against changing the device
clock after synchronization.

### Android: multithreading and local storage

Multithreading uses Kotlin coroutines. The rule followed everywhere: disk and network work runs on
`Dispatchers.IO`; state for Compose is updated from `viewModelScope`, which runs on Main.

| Owner / strategy | Location | Why |
|---|---|---|
| Camilo: nested coroutines on IO | [PerformanceViewModel.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/ui/performance/PerformanceViewModel.kt): `viewModelScope.launch` → `withContext(io)` → four `async` requests (dashboard, BQ-01 feed loads, BQ-05, BQ-10) awaited together | The four requests are independent; in parallel the tab waits for the slowest one instead of the sum. The previous job is cancelled when the period changes, so a late answer cannot overwrite the new period ([#77](https://github.com/cmolina12/UniEat-Android/pull/77)) |
| Camilo: one coroutine on IO, result on Main | [ReportQueue.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/ReportQueue.kt), [PerformanceSnapshots.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/PerformanceSnapshots.kt), [OfflineStore.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/OfflineStore.kt): `withContext(Dispatchers.IO)` for every read/write; the caller resumes on Main | File and database access must never block the UI thread |
| Camilo: background work with constraints | [ReportFlushWorker.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/ReportFlushWorker.kt): WorkManager `CoroutineWorker`, `NetworkType.CONNECTED`, exponential backoff from 30 s, unique work (`KEEP`) | Sends queued reports when the signal returns, even if the app was closed; one worker at a time |
| Camilo: serialized file access | `FileOfflineStore`: one `Mutex` around every file operation | A draft saved while the screen also reads it never sees a half-written file |
| Samuel: fair `Mutex` around shared state | [CachePilot.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/pilot/CachePilot.kt): every change to the open visit runs inside `mutex.withLock` | The feed (Main), the event tracker (IO) and the upload worker update the same visit; the lock keeps start → draw → failure in order and avoids lost updates ([#93](https://github.com/cmolina12/UniEat-Android/issues/93)) |
| Samuel: fire-and-forget recording on IO | `FeedViewModel` launches `startPilotLoad` without awaiting it; `CachePilot.save` uses `withContext(io)` | Recording never delays the render it measures, and Room never runs on Main |
| Samuel: background upload with constraints | [CachePilotUpload.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/pilot/CachePilotUpload.kt): `CachePilotUploadWorker` (`CoroutineWorker`), `NetworkType.CONNECTED`, exponential backoff from 30 s, unique work `unieat-cache-pilot-flush` (`KEEP`); at launch `startCachePilot()` closes finished visits without needing network | Visits are sent even if the app was closed; closing does not wait for the network-constrained job |
| Samuel: fifth parallel `async` | `PerformanceViewModel.load`: BQ-13 summary requested together with Camilo's four requests (admin only) | The tab still waits for the slowest request, not the sum |
| Juan José: three `async` reads awaited together | [WaitMeasurementViewModel.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/ui/wait/WaitMeasurementViewModel.kt): `finishMeasurement` launches on `Dispatchers.IO` and starts `async` reads of arrival time, menu id and version, then awaits them. The children inherit IO from the parent `launch` | Structured concurrency: if one read fails, the parent cancels the other two. The time gain is small because DataStore keeps preferences in memory after the first read ([#83](https://github.com/cmolina12/UniEat-Android/issues/83)) |
| Juan José: one coroutine on IO, result on Main | `tryAgain` reads the pending report, sends it and deletes it inside one `launch(Dispatchers.IO)`, then `withContext(Dispatchers.Main)` shows a Toast, both when it was sent and when it stayed saved offline. `finishMeasurement` calls it right after saving | Replaces two nested coroutines joined by a callback. Disk and network stay off the UI thread, and the Toast runs on Main as Android requires |
| Juan José: `Mutex` around check-then-write | `refreshCanFinish`, `saveArrivalVM` and `finishMeasurement` run their cache and DataStore steps inside `cacheMutex.withLock` | `LruCache` is thread-safe per call, but "look up, read DataStore, store" is three steps. Without the lock, a stale "no arrival" could be cached right after an arrival was saved and "Ya me atendieron" would not appear. `Mutex` and not `synchronized`, because the block suspends |
| Juan José: sixth parallel `async` (BQ-15) | `PerformanceViewModel.load`: the current feed is requested together with the other five requests (admin only) and grouped by `lineCongestion` on IO | The tab still waits for the slowest request, not the sum; `runCatching` keeps a failure from hiding the rest of the dashboard |

| Storage (Camilo) | Data and scope | Rationale |
|---|---|---|
| **Relational, Room** | [PendingReport.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/PendingReport.kt): `pending_reports` table with the report, its menu version and the time it was observed | A report made in a basement is not lost; it is sent later with the version the student actually saw. Rows survive a process restart ([#69](https://github.com/cmolina12/UniEat-Android/pull/69)) |
| **Preferences, DataStore** (`unieat_settings`) | [PerformancePreferences.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/PerformancePreferences.kt): Rendimiento period (7/28). [ProfileCache.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/ProfileCache.kt): last `GET /me` for the signed-in user id | Small key-value settings. The saved profile keeps the role, the tabs and the role sections when the app is opened offline ([#70](https://github.com/cmolina12/UniEat-Android/pull/70), [#71](https://github.com/cmolina12/UniEat-Android/pull/71)) |
| **Files, app-private JSON** | `PerformanceSnapshots`: last dashboard per role and period. [OfflineStore.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/OfflineStore.kt): last lists and drafts of Publicar, Mis establecimientos and Admin | Larger structured results. Each file is written to a temporary file and moved over the old one (atomic), so a crash never leaves a damaged copy ([#70](https://github.com/cmolina12/UniEat-Android/pull/70), [#72](https://github.com/cmolina12/UniEat-Android/pull/72)) |

| Storage (Juan José) | Data and scope | Rationale |
|---|---|---|
| **Key-value, DataStore Preferences** | [WaitMeasurementStore.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/WaitMeasurementStore.kt), file `unieat_wait_measurement`: the current arrival (`arrived_at`, `menu_id`, `version`) and one pending measurement (`pending_minutes`, `pending_menu_id`, `pending_version`) | A few scalar values with no relations, so a database is not needed. They survive closing the app, so a student who leaves the app while in line can still finish the measurement. The arrival is replaced inside one `edit {}` only when it is older than 45 minutes or belongs to another menu or version, so reopening the detail does not restart the clock ([#82](https://github.com/cmolina12/UniEat-Android/issues/82)) |
| **Relational, Room** (`wait_history.db`, separate from `unieat.db`) | [WaitHistory.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/WaitHistory.kt): `wait_records` table (id, menu id, minutes, measured at), one row per finished measurement | Its own database, so Camilo's and Samuel's `unieat.db` (version 2, with a migration) is not touched and needs no new migration. Kept for per-menu queries; the app does not read it yet |
| **File, app-private** | [SentReportsLog.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/SentReportsLog.kt): `wait_reports.log`, one line `time,menuId,minutes` per report that reached the server | A plain append-only record of what was actually sent, separate from the pending measurement |

Juan José keeps one arrival and one pending measurement at a time; a new one replaces the previous. All of his data is cleared on
sign-out (except in demo mode, which always counts as signed out), so a pending measurement never goes out with the next account's session.

| Storage (Samuel) | Data and scope | Rationale |
|---|---|---|
| **Relational, Room** (database version 1 → 2) | [CachePilotSession.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/pilot/CachePilotSession.kt): `cache_pilot_sessions`, one row per visit (variant, connection, copy age, render times, outcome, selected, closed, uploaded). `MIGRATION_1_2` in [UniEatDatabase.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/UniEatDatabase.kt) | A visit is updated in place several times and queried by state (open, pending upload). The migration only creates the new table, so reports waiting in Camilo's `pending_reports` survive the update ([#92](https://github.com/cmolina12/UniEat-Android/issues/92)) |
| **Preferences, DataStore** (`unieat_settings`) | `cache_pilot_user_id`: the account that joined the pilot | Consent is one key-value pair read on every feed load; the group is recomputed from it, never stored |

Samuel's uploaded visits are kept 29 days (enough for the 28-day report) and then deleted; leaving the pilot deletes the unsent ones.
Everything is account-scoped and deleted on sign-out. A file that cannot be read (damaged or from an older model)
counts as "nothing saved" instead of crashing.

## 5. Eventual connectivity by feature

### iOS: strategy, useful offline actions and recovery

[ConnectivityService][src-connectivity] observes the network path and API availability separately. A path
does not guarantee internet/service access. Contextual notices distinguish **“Sin conexión a internet”** from
**“No podemos conectar con UniEat”**. A shared public `/health` retry requires no user token and avoids
simultaneous probes. Cancelled/old-session requests do not mark the current session offline.

The protection is useful local navigation/actions plus feedback, not one generic message replacing all screens.

| View / strategy | Offline navigation and functionality | Recovery / explicit limit |
|---|---|---|
| Login / registration: network only | Form stays editable; explains why it cannot be submitted | Retry service, then sign in; no authentication of a new account offline |
| Today / offline feed: memory/network with durable fallback | Opens the dated user/filter copy or compatible catalog; navigates to detail, filters and saved content; known expired/closed menus excluded | Refresh/retry and reconnection fetch current data; absence of copy differs from a valid empty result |
| Filters: local computation | Edit/reset constraints, apply them to the downloaded catalog and reuse recent results; GPS may operate using downloaded coordinates | Online ranking/unknown remote changes require service; matching price and diet belong to the same dish |
| Pick for me: shared local result | Choose compatible options from the applied feed and open detail | States copy age; no invented alternatives if compatible content is missing |
| Saved: relational local read/write | Read/remove bookmarks and open saved menu data after relaunch | Detail verifies changes when online; saved date/expiry are explicit |
| Detail: memory → file/initial snapshot plus network | View copy, save/select/record arrival and prepare a report according to known menu validity | No-path load does not attempt HTTP; reconnect/pull refresh is automatic for BQ-04 accounting; unknown remote closure remains unverifiable |
| Report / queue observation: queued write | Form remains usable; report saved to SwiftData with stable ID/version/observed time before pending confirmation | Send after reconnection; 429/5xx/session failures retain it; permanent rejection stays visible; local-write failure is reported |
| Publish / edit / close: local draft, network-only mutations | New-publication draft and loaded list/form retained; missing list differs from server-confirmed empty | Revalidate account/list after reconnection; publishing/closing/edits require server permissions and version checks; no automatic queue of privileged edits |
| Profile: account copy and local reports | Dated snapshot restores tabs and local information by UUID; bookmarks, pending reports and sign-out remain accessible | Snapshot does not grant authority; `/me` replaces it on verification, including role revocation |
| Establishment request: view state plus GPS | Form and pin retained while the view/session exists | Geocoding/submission need connectivity; no claim that this form survives killing the app |
| Roles / approvals: last downloaded lists | Read available lists; preserve navigation | Disabled changes explain why; fresh verification required; no downloaded list is not “zero requests” |
| Rendimiento / restaurant metrics: period cache | Read an available 7/28-day response with its date, switch period or navigate | No disk persistence of panels; absent period is explicit, no infinite spinner or invented zeros. Polling pauses offline/resumes online; account check at most every 120 s, server authorizes every request |

### iOS: reproducible connectivity scenarios

These are implementation/demo protocols; §7 distinguishes automated checks from the physical demonstration. Screenshots are optional.

| Scenario | Actions to reproduce | Expected behavior / what to record |
|---|---|---|
| No signal / basement | Load online, save content, enable airplane mode, terminate/relaunch | Today/Filters/Saved/Pick for me remain navigable using downloaded data; copy date/absence is clear. Open cached detail; do not claim fresh remote validity. |
| Cold launch without a copy | Use an account/context with no downloaded snapshot and open a protected screen offline | Honest missing-copy state, navigation/retry available; no fabricated menus, lists or zero metrics. |
| Signal lost / elevator | Drop network during a refresh, then after data has loaded | Existing result/form remains; no cancelled-request error; late session/period results do not replace current state. |
| Weak network / service unreachable | Keep a path but delay/fail the service while a compatible copy exists | Copy remains usable, pending refresh/error is explicit, retry checks service without discarding local work. No measured timeout/latency claim is made here. |
| Report while disconnected | Select a valid known menu, submit a report offline, relaunch, restore service | Pending row survives; original ID/version/time preserved; upload acknowledgement removes only that report. |
| Reconnect / changed permissions | Relaunch with dated restaurant/admin account data, reconnect and refresh account | Navigation is preserved offline, privileged mutations blocked until verification; server role/list replaces the copy. |
| Account boundary / storage failure | Switch accounts with work in flight; exercise failed local persistence in tests | No cross-user content or recreation after manual cleanup; a failed write does not show successful local storage. |

GPS may work offline; external Maps routing/geocoding has its own availability. Connectivity feedback does
not guarantee that unknown server updates or remote permissions have been verified.

### iOS: behavior on a physical iPhone (Juan's views)

Airplane mode on Juan's iPhone (iOS 27.2), app built from `main` `572559b`, 30 October 2026, 9:26–9:29 p.m.
Each view keeps working with its own message instead of one generic offline screen. Screenshots from left to right:

<p>
<img src="assets/sprint3-ios/detail-offline.jpg" width="210" alt="Menu detail opened offline from the saved copy">
<img src="assets/sprint3-ios/report-queued-offline.jpg" width="210" alt="Report sheet offline: the report is saved and sent later">
<img src="assets/sprint3-ios/publish-draft-offline.jpg" width="210" alt="Publish form offline with the recovered draft">
<img src="assets/sprint3-ios/rendimiento-offline.jpg" width="210" alt="Rendimiento offline showing the last panel for the period">
</p>

1. **Detail offline** · **Memory → file → network.** The detail opens from the saved copy with its time ("copia guardada a las 9:04 p.m.; puede haber cambios"). Validity, version and reported changes stay readable; saving and preparing reports remain available.
2. **Report queued** · **Queued write.** The report is stored in SwiftData with its ID, menu version and observed time: "Tu reporte quedó guardado y se enviará cuando el servicio esté disponible". It is sent automatically when the service returns.
3. **Publish draft** · **Local draft, network-only publish.** The form is autosaved on the device ("Recuperamos tu borrador · Borrador guardado en este dispositivo"); publishing, editing or closing a menu is disabled until there is connection.
4. **Rendimiento offline** · **Period cache.** The last panel for the selected period stays visible with its update time; switching between 7 and 28 days uses the panel cache. Figures are not refreshed until the connection returns.

### iOS: behavior on a physical iPhone (Kevin's views)

Same iPhone and build, airplane mode, 30 October 2026, 9:34–9:35 p.m., after loading online and relaunching the app. Screenshots from left to right:

<p>
<img src="assets/sprint3-ios/today-offline.jpg" width="210" alt="Today feed offline from the saved copy with the applied budget">
<img src="assets/sprint3-ios/filters-offline.jpg" width="210" alt="Filters offline applied to the saved catalog">
<img src="assets/sprint3-ios/saved-offline.jpg" width="210" alt="Saved menus offline with their save date">
<img src="assets/sprint3-ios/pick-for-me-offline.jpg" width="210" alt="Pick for me offline using the downloaded options">
</p>

1. **Today offline** · **Durable feed copy (SwiftData).** Today shows the downloaded menus for the applied filters ("Hasta $20.000"); detail, filters and Pick for me stay reachable. Queue data is shown as "Fila sin datos", never as zero.
2. **Filters offline** · **Local filtering.** Filters stay editable and are applied to the catalog saved at 9:34 p.m., with the offline-filter LRU reusing recent results; availability is checked again when the connection returns.
3. **Saved offline** · **Relational saved menus.** Bookmarks are read from SwiftData for this account with their save date; expired copies are marked and their current state is checked in the detail when online.
4. **Pick for me offline** · **Shared local result.** Pick for me uses the same applied filters and downloaded options ("8 opciones compatibles"), labels the copy age and hides expired menus.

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

The subgroup's existing image files remain in wiki history/assets as optional supporting material;
no screenshot upload is imposed as an acceptance criterion here.

### Android: eventual connectivity by view (Samuel)

| View / scenario | Strategy (class 15) | Behavior without signal and recovery | PR |
|---|---|---|---|
| Login and sign-up | Network only, **explained before sending** | [LoginViewModel.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/ui/auth/LoginViewModel.kt) observes `ConnectivityMonitor`: offline, the button is disabled and a notice says signing in needs internet; nothing is sent (no wait for a timeout), typed fields stay and field errors are still shown. The notice clears itself when the signal returns | [#106](https://github.com/cmolina12/UniEat-Android/pull/106) |
| Feed, pilot `cache_enabled` and non-participants | Cache then network; network falling back to cache | Saved copy (≤ 24 h) on screen while the request runs and when it fails, with its time | [#106](https://github.com/cmolina12/UniEat-Android/pull/106) |
| Feed, pilot `online_only` | Network only (the pilot's control) | Explicit message naming the group and how to leave it in Perfil; leaving restores the cache at once | [#106](https://github.com/cmolina12/UniEat-Android/pull/106) |
| Pilot visits | Queued write (Room + WorkManager) | Recorded offline, sent with network, retried with backoff; a repeated `session_id` is ignored by the server | [#106](https://github.com/cmolina12/UniEat-Android/pull/106) |
| BQ-13 card in Rendimiento | Network falling back to local data | Without the server, the report is computed from this device's visits and labelled "Solo este dispositivo" | [#106](https://github.com/cmolina12/UniEat-Android/pull/106) |
| Perfil pilot card | Local only | Joining or leaving works offline (DataStore); nothing waits for the network | [#106](https://github.com/cmolina12/UniEat-Android/pull/106) |

The feed, filter and recommendation views of Juan José keep the Sprint 2 behavior listed above; his Sprint 3
connectivity work is tracked in [#85](https://github.com/cmolina12/UniEat-Android/issues/85) and [#46](https://github.com/cmolina12/UniEat-Android/issues/46).

### Android: eventual connectivity by view (Juan José)

| View / scenario | Strategy (class 15) | Behavior without signal and recovery | Issue |
|---|---|---|---|
| "Ya me atendieron" in the menu detail (BQ-06 measured wait) | Local first (DataStore); the report is a queued write tried on the tap and again when a detail opens | Confirming arrival and tapping "Ya me atendieron" need no signal: the arrival time and the measured minutes are saved on the phone. The pending measurement is sent as a `long_line` report with `observedWaitMinutes` right after the tap and again whenever a menu detail opens. With signal it is deleted and the Toast "Tu medición de espera se envió" appears; offline (`ApiException.OFFLINE`) it stays saved and the Toast "Sin señal: tu medición quedó guardada y se enviará al abrir un menú con conexión" appears | [#85](https://github.com/cmolina12/UniEat-Android/issues/85) |
| Basement or elevator while waiting in line | Local first (DataStore) | The app can be closed while waiting: the arrival survives in DataStore for 45 minutes, so "Ya me atendieron" is offered again when the detail is reopened, even from the saved copy | [#82](https://github.com/cmolina12/UniEat-Android/issues/82) |
| "Elige por mí" with "Menor fila" | Saved copy (Camilo's) plus a notice of its own | When the copy shown offline has no menu with recent wait data, "Menor fila" falls back to the backend order, the same as "Mejor puntuada". The screen says "Sin conexión y sin datos de fila recientes en esta copia: te mostramos el orden normal"; the notice goes away when the list reloads with signal | [#85](https://github.com/cmolina12/UniEat-Android/issues/85) |
| BQ-15 card in Rendimiento | Network only | Not saved with the offline copy: without signal the card does not appear, and it comes back when the dashboard reloads with signal | [#79](https://github.com/cmolina12/UniEat-Android/issues/79) |

Limits: one pending measurement is kept at a time (a new one replaces it), and there is no WorkManager job, so it is retried on the tap and when a detail opens, not in the background.

## 6. Caching policies

### iOS: actual structures, parameters and decisions

| Owner / cache | Structure, key and policy | Reason / invalidation |
|---|---|---|
| Kevin: [FeedMemoryCache][src-feed-cache] | NSCache, user + normalized filters; 12 entries; JSON cost target 4 MiB; TTL 30 s checked by application | Return to recent filter context without another request. Explicit refresh bypasses it; account/publication changes invalidate. NSCache may evict before its limits. |
| Kevin: [OfflineFilterCache][src-filter-cache] | Dictionary + doubly linked list LRU; 4 results; TTL up to 30 s; max encoded entry 1 MiB | Reuse local catalog filtering, separate from online cache. Lookup/promotion/removal O(1); filtering/encoding O(n). Earlier validity/publication/queue boundaries expire entries; catalog/user/publication changes and clock rollback invalidate. |
| Kevin: [FeedImageStore / KingfisherSetup][src-images] | Kingfisher 8.14.0, processed image 720×480; 100 images / 50 MiB memory; disk 50 MiB / 7 days; common cache/processor and URL request coordinator | Heavy photos share one active download/store across prefetch and views, with at most four active recoveries. Import legacy JPEG/Kingfisher copies even offline, remove old file only after new disk copy is confirmed. |
| Juan: [DetailMemoryCache][src-detail-cache] | Custom LRU, dictionary + recency array; key user/menu; 20 details; TTL 60 s; replacement does not add another entry | Reopening detail avoids file read/JSON decoding; access promotes, 21st insert evicts least recent. Recency-array operations are O(n), acceptable for this small bound; it is not claimed as a linked-list O(1) implementation. Clears on account change. |
| Juan: [PanelMemoryCache][src-panel-cache] | NSCache with boxed values, period key 7/28; countLimit 2 **per role cache**; no separate TTL | Fast period switching and memory-pressure eviction. Admin/restaurant caches are separate, clear on account change and replace on successful refresh. Returned periods are dated; cache eviction is an ordinary missing-copy case. |
| Kevin: SwiftData feed copies | Durable account/filter/catalog snapshots, count-bounded and assessed for known validity | Recovery after process restart, not a memory cache or fresh server result. Described under storage to distinguish guarantees. |

Authenticated JSON transport uses an ephemeral session without URLCache; application caches provide explicit
identity/filter boundaries. Public photos can be shared between accounts. Memory-cache limits/costs are
policies, **not measured resident RAM or guaranteed retention**. Panel/detail memory does not survive process
death. Image Caches may be purged; legacy files not yet used can temporarily occupy disk beyond the active
cache limit until migrated/expired. Physical latency, memory, energy and download savings await §7 measurements.

Stable feed rows prevent complete card reconstruction on every load. A contextual task records the pilot's
feed exposure when session/assignment/version/source/evidence changes, including copy → live. Compatible
data, including a valid empty result, stays visible while refreshing. Network data renders before waiting
for persistence; durable catalog age avoids redundant loads, and background catalog warm-up does not
prefetch every photo or count as a user's BQ-03 query.

### Android caching policies (Camilo)

| Cache | Parameters and invalidation | Justification |
|---|---|---|
| **Coil** image cache | Memory and disk cache of the library for establishment photos in the feed and the detail | Photos are the heaviest content; scrolling back or opening the detail does not download them again ([#64](https://github.com/cmolina12/UniEat-Android/pull/64)) |
| **`LruCache`** ([MenuDetailCache](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/cache/MenuDetailCache.kt)) | `androidx.collection.LruCache<String, Entry>`, up to **20** menu details, key = menu id. A menu that returns 410 (closed/expired) is removed; cleared on sign-out | A student compares a few menus going back and forth. 20 details are far below 1 MB and cover one lunch decision. LRU keeps the ones being compared and evicts the oldest. Access is synchronized, so it is safe from any coroutine ([#76](https://github.com/cmolina12/UniEat-Android/pull/76)) |
| **`SparseArrayCompat`** in [PerformanceViewModel](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/ui/performance/PerformanceViewModel.kt) | Int key = period in days (7 or 28), value = last dashboard for that period; replaced on every successful load | Int keys without autoboxing and two entries at most, so a `HashMap<Integer, …>` would waste memory. Switching back to a period is instant ([#76](https://github.com/cmolina12/UniEat-Android/pull/76)) |

### Android caching policies (Samuel)

| Cache | Parameters and invalidation | Justification |
|---|---|---|
| **Feed cache policy as a Strategy** ([FeedCachePolicy.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/repository/FeedCachePolicy.kt)) | `CacheThenNetwork` (copy while loading and when offline) or `NetworkOnly` (neither); chosen by `FeedCachePolicy.of(variant)`. Non-participants get `CacheThenNetwork` | The only thing the BQ-13 pilot changes; `FeedViewModel` has no branches per group, so both variants run the same code ([#94](https://github.com/cmolina12/UniEat-Android/issues/94)) |
| **TTL 24 h** on the saved feed | `FeedCachePolicy.MAX_COPY_AGE`; an older copy is ignored and the copy age is sent to the pilot | Menus last at most a day; an older copy would show an empty list that reads as "no menus match", which is false |

### Android caching policies (Juan José)

| Cache | Parameters and invalidation | Justification |
|---|---|---|
| **`LruCache`** of arrivals (`arrivalCache` in [AppContainer.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/AppContainer.kt), read in [WaitMeasurementViewModel.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/ui/wait/WaitMeasurementViewModel.kt)) | `androidx.collection.LruCache<String, Long>`, up to **20** entries, key = menu id, value = arrival time or `0L` for "no arrival" (LruCache does not accept null). `evictAll()` after every write or delete of the arrival in DataStore. Freshness (45 min) is computed on every read from the stored time | 20 because the campus has few restaurants (17 in the seeds, about 8 active in the feed) and each entry is a string and a long. Everything is evicted because DataStore keeps only one arrival, so saving one for another menu makes every cached answer wrong. The look-up → DataStore → store sequence runs inside a `Mutex`, so a stale "no arrival" cannot be cached while an arrival is being saved. Logcat tag `ArrivalCache` shows `hit` / `miss` ([#84](https://github.com/cmolina12/UniEat-Android/issues/84)) |
| **`SparseArrayCompat`** in [RecommendScreen.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/ui/feed/RecommendScreen.kt) ("Elige por mí") | Int key = `index % menus.size`, value = the `DailyMenu` chosen by the active strategy; at most one entry per menu. Created with `remember(content.menus, strategy)`, so it is emptied when the list or the criterion changes; an empty list skips the cache | Int keys in two plain arrays (a sorted `int[]` and the values), with no `Integer` boxing and no `Entry` objects, so it uses less memory than `HashMap<Int, DailyMenu>`. Keys arrive in order, so inserts append at the end. The cache follows the list, not the index reset, so when the network answer replaces the saved copy an old pick is never shown. Each new "Elegir otra opción" is a miss; after a full loop the positions hit. "Menor fila" stays fixed until the list changes. Logcat tag `PickCache` ([#84](https://github.com/cmolina12/UniEat-Android/issues/84)) |

The disk copies of §4 (feed, Rendimiento, lists) survive a process restart; the in-memory caches above only make
the current session faster and are never presented as live data.

## 7. Verification and evidence register

### iOS and shared backend: verified checks

| Scope / revision | Actual evidence | Meaning / limits |
|---|---|---|
| iOS `main` `572559b` | **71 app XCTest on Juan's physical iPhone (iOS 27.2)**, zero failures; [last complete simulator CI][ios-ci] at `fb8854e`: 12 core + 71 app tests | Includes cache, BQ-04/usual-wait decoding, dish-removal and earlier storage/session/feed/image/report tests. |
| Backend `main` `245e4e8` | [CI run 41157898405][back-ci]: **37 domain tests, 6 dashboard tests, 28 API tests, 39 pgTAP assertions**, all passed | Includes BQ-12 tests; synthetic SQL fixtures are transaction-rolled-back test data, not participants. |
| Shared environment, 30–31 October | Migrations `bq04_clarity`, `wait_history` and `bq12_searches` applied; `api-v1` deployed after each backend PR | Read-only checks confirmed BQ-04, usual-wait and BQ-12 responses in production. |
| Shared environment, read-only check 30 October | `api-v1` **v13 ACTIVE**, all **14 local/remote migration entries aligned**, including BQ-04 and historical wait | This verifies deployment metadata/history and BQ-08's database aggregate. The [earlier v12 deployment record][back-deployment] remains historical; this check does not claim a new authenticated HTTP walkthrough. |
| Earlier integration evidence | [#52 CI](https://github.com/k-alvarezr/UniEat---iOS/actions/runs/41030639676), [#53 CI](https://github.com/k-alvarezr/UniEat---iOS/actions/runs/41053353103), [#61 CI](https://github.com/k-alvarezr/UniEat---iOS/actions/runs/41096035267) | Historical regression records and authorship. Current source/CI above supersede old policy/name descriptions. |

The recorded deployment verified Auth, JWT/role enforcement, automatic feed/detail, consent/platform checks,
RLS/private RPC grants and retry timestamps; diagnostic identity/test assignments were removed or rolled back.
Existing data and demo cron jobs were preserved. The record had no real pilot assignments; it does not claim
current participant counts or an efficacy result. The implemented analytics use the shared database/pipeline
and existing panel.

**Demonstration data.** To show the queue indicator during the viva, the production database contains wait reports for the
previous two weeks marked `note = '[demo-bq07]'` (script `scripts/demo/fila_historial_seed.sql`). They are demonstration
data, not real observations, and are removed with `fila_historial_cleanup.sql`. Recent waits are shown live by
reporting from three accounts. BQ-12 uses real searches only.

### iOS: demonstration and verification

The activity's wiki item 2 (page 2) requires describing eventual-connectivity scenarios, justifying the
strategies and showing how the app behaves. It does **not** prescribe screenshots, a screenshot count or
one image upload per view. The viva voce rubric requires useful offline navigation/features, code and
explanation; the activity also requires a real-device demonstration. Screenshots are an optional way to
support this, not an additional mandatory deliverable.

The scenarios and expected behavior are documented in §5. Demonstrate Today/Filters/Saved/Pick for me,
detail/report retry, publication draft/permission recovery and period-specific metrics on the submitted
physical-device build. Record an honest short result if documenting a run; no screenshot placeholder is
required. Automated CI is not a claim that this physical walkthrough already happened.

The remaining team QA follow-ups are [#44 physical-device regression/delivery][i44], [#59 cross-review][i59]
and [#60 Instruments][i60]. Instruments measurements can substantiate performance claims; an Instruments
upload is not separately prescribed by the supplied activity/rubric. No measured speedup is claimed here.

### Android verification and evidence

All 307 Android JVM unit tests pass on `main` with [#87](https://github.com/cmolina12/UniEat-Android/pull/87), [#88](https://github.com/cmolina12/UniEat-Android/pull/88), [#98](https://github.com/cmolina12/UniEat-Android/pull/98), [#106](https://github.com/cmolina12/UniEat-Android/pull/106) and [#107](https://github.com/cmolina12/UniEat-Android/pull/107) (`./gradlew testDebugUnitTest`); #107 makes the elevator case follow Samuel's cache policy. They include the offline
store and DataStore round trips, the report queue, offline Profile/Publicar/Admin states, LRU eviction order and
removal on 410, the SparseArray period switch, the outdated-period race, and timeouts treated as offline. The
backend BQ-10 function, endpoint and the demo-menu refresh are covered by the [backend CI](https://github.com/EstebanRojas01/UniEat---iOS-Back/actions).

Camilo's views were tested on the emulator with the student, restaurant and admin accounts (airplane mode, cold
start offline, rotation, process death, mock GPS, denied location permission, sign-out offline); results are in
each PR. The demo menus are renewed by pg_cron ([backend #12](https://github.com/EstebanRojas01/UniEat---iOS-Back/pull/12)) so the catalog stays valid for the TAs.

**Samuel ([#106](https://github.com/cmolina12/UniEat-Android/pull/106)).** 48 new JVM unit tests: pilot recorder, report,
upload and API contract, feed policies and TTL, the decorator, offline login, consent switch and dashboard. Backend
migration `20261031000000_bq13_cache_pilot.sql` (table with RLS and check constraints, `cache_pilot_variant`,
`cache_pilot_summary`) was run on a local PostgreSQL and the `api-v1` handler type-checked; deployment to the shared
project is pending with Kevin. Manual checks on an **Android 15 emulator (Pixel 8)** against the shared Supabase project:

| What | Result |
|---|---|
| Room migration: `main` installed with a report waiting offline, then #106 installed on top | App opens; "1 reporte esperando señal" kept and sent when the signal returns |
| Visits in `cache_pilot_sessions` (App Inspection) | Cache-enabled: first menus from the copy in 35 ms, selection recorded; the visit ends on the next launch |
| Online-only group offline | Message naming the group and the way out, no saved menus |
| BQ-13 card | "Solo este dispositivo", visits per group, time to menus, ended without selection |
| Login offline | Notice and disabled button; enabled again when the signal returns |

**Juan José (wait measurement and caches).** How to check it on the emulator or a phone, with Logcat filtered by `ArrivalCache` and `PickCache`:

| What | Expected |
|---|---|
| Open the same menu detail twice | `ArrivalCache miss`, then `hit` |
| "Elige por mí": tap "Elegir otra opción" until the list loops | `PickCache miss` for each new position and `hit` after the loop; changing the criterion starts again with `miss` |
| Confirm arrival within 50 m of the restaurant (or with a mock location), wait at least 1 minute, turn the network off and tap "Ya me atendieron" | Toast "Sin señal: tu medición quedó guardada…"; the measurement stays pending |
| Turn the network on and open a detail | Toast "Tu medición de espera se envió" |
| "Elige por mí" offline with a copy older than 30 minutes, criterion "Menor fila" | Notice "Sin conexión y sin datos de fila recientes en esta copia…" |
| Rendimiento as admin, with signal | BQ-15 card with several areas, menus per group and average wait; without signal the card is not shown |

| Required evidence | Who | Status |
|---|---|---|
| Real Android device run | Team | [#56](https://github.com/cmolina12/UniEat-Android/issues/56), pending |
| Offline scenarios and behavior | Camilo | Documented in §5; original optional images retained in the wiki files/history |
| APK through Firebase to the 7 TAs and Teams message | Team | [#57](https://github.com/cmolina12/UniEat-Android/issues/57), pending |
| Samuel's BQ-13 and strategies | Samuel | App implemented and documented (§2–§6, [#106](https://github.com/cmolina12/UniEat-Android/pull/106)) |
| Juan José's BQ and strategies | Juan José | Storage, multithreading, caching and connectivity in `main` and documented (§2, §4–§6, [#81](https://github.com/cmolina12/UniEat-Android/issues/81)–[#85](https://github.com/cmolina12/UniEat-Android/issues/85)); BQ-15 card in Rendimiento (§3), [#79](https://github.com/cmolina12/UniEat-Android/issues/79), [#80](https://github.com/cmolina12/UniEat-Android/issues/80) |
| Bloque Neón submission | Team | [#58](https://github.com/cmolina12/UniEat-Android/issues/58), sent |


## 8. Ethics video

[Sprint 3 ethics video](<https://drive.google.com/file/d/1GA1ZKozNdxpsNzjByV1e1SqTxCEF3Gg2/view?usp=sharing>)

[ios-repo]: https://github.com/k-alvarezr/UniEat---iOS
[ios-tree]: https://github.com/k-alvarezr/UniEat---iOS/tree/572559b
[ios-ci]: https://github.com/k-alvarezr/UniEat---iOS/actions/runs/41155343708
[back-repo]: https://github.com/EstebanRojas01/UniEat---iOS-Back
[back-ci]: https://github.com/EstebanRojas01/UniEat---iOS-Back/actions/runs/41157898405
[kanban]: https://github.com/users/k-alvarezr/projects/2/views/6
[ios-milestone]: https://github.com/k-alvarezr/UniEat---iOS/milestone/4
[back-milestone]: https://github.com/EstebanRojas01/UniEat---iOS-Back/milestone/1
[back-i15]: https://github.com/EstebanRojas01/UniEat---iOS-Back/issues/15
[back-bq08]: https://github.com/EstebanRojas01/UniEat---iOS-Back/blob/2c1ca98ec479731c072284a160de457b4cb007ef/docs/sprint3-bq08.md
[back-deployment]: https://github.com/EstebanRojas01/UniEat---iOS-Back/blob/2c1ca98ec479731c072284a160de457b4cb007ef/docs/supabase-deployment-2026-10-30.md
[ios-architecture]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/docs/architecture.md
[i36-close]: https://github.com/k-alvarezr/UniEat---iOS/issues/36#issuecomment-6529555543
[i29]: https://github.com/k-alvarezr/UniEat---iOS/issues/29
[i30]: https://github.com/k-alvarezr/UniEat---iOS/issues/30
[i31]: https://github.com/k-alvarezr/UniEat---iOS/issues/31
[i32]: https://github.com/k-alvarezr/UniEat---iOS/issues/32
[i33]: https://github.com/k-alvarezr/UniEat---iOS/issues/33
[i34]: https://github.com/k-alvarezr/UniEat---iOS/issues/34
[i35]: https://github.com/k-alvarezr/UniEat---iOS/issues/35
[i36]: https://github.com/k-alvarezr/UniEat---iOS/issues/36
[i37]: https://github.com/k-alvarezr/UniEat---iOS/issues/37
[i38]: https://github.com/k-alvarezr/UniEat---iOS/issues/38
[i39]: https://github.com/k-alvarezr/UniEat---iOS/issues/39
[i43]: https://github.com/k-alvarezr/UniEat---iOS/issues/43
[i44]: https://github.com/k-alvarezr/UniEat---iOS/issues/44
[i54]: https://github.com/k-alvarezr/UniEat---iOS/issues/54
[i59]: https://github.com/k-alvarezr/UniEat---iOS/issues/59
[i60]: https://github.com/k-alvarezr/UniEat---iOS/issues/60
[i62]: https://github.com/k-alvarezr/UniEat---iOS/issues/62
[pr40]: https://github.com/k-alvarezr/UniEat---iOS/pull/40
[pr41]: https://github.com/k-alvarezr/UniEat---iOS/pull/41
[pr42]: https://github.com/k-alvarezr/UniEat---iOS/pull/42
[pr45]: https://github.com/k-alvarezr/UniEat---iOS/pull/45
[pr47]: https://github.com/k-alvarezr/UniEat---iOS/pull/47
[pr49]: https://github.com/k-alvarezr/UniEat---iOS/pull/49
[pr51]: https://github.com/k-alvarezr/UniEat---iOS/pull/51
[pr52]: https://github.com/k-alvarezr/UniEat---iOS/pull/52
[pr53]: https://github.com/k-alvarezr/UniEat---iOS/pull/53
[pr61]: https://github.com/k-alvarezr/UniEat---iOS/pull/61
[pr65]: https://github.com/k-alvarezr/UniEat---iOS/pull/65
[pr71]: https://github.com/k-alvarezr/UniEat---iOS/pull/71
[pr72]: https://github.com/k-alvarezr/UniEat---iOS/pull/72
[pr73]: https://github.com/k-alvarezr/UniEat---iOS/pull/73
[pr74]: https://github.com/k-alvarezr/UniEat---iOS/pull/74
[src-container]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/App/AppContainer.swift
[src-session]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/App/SessionStore.swift
[src-clock]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/App/ServerClock.swift
[src-auth]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Features/Auth/AuthViewModel.swift
[src-profile]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Features/Profile/ProfileView.swift
[src-feed-view]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Features/Feed/FeedView.swift
[src-feed]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Features/Feed/FeedViewModel.swift
[src-filters]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Features/Feed/FiltersViewModel.swift
[src-filter-rules]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/Packages/UniEatCore/Sources/UniEatCore/OfflineMenuFiltering.swift
[src-recommend]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Features/Recommend/RecommendationViewModel.swift
[src-saved]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Features/Profile/SavedMenusViewModel.swift
[src-local-models]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Storage/LocalContentModels.swift
[src-detail]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Features/Detail/MenuDetailViewModel.swift
[src-detail-service]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Services/MenuDetailService.swift
[src-wait-card]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Features/Detail/WaitTimeCard.swift
[src-pilot]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Services/WaitIndicatorPilot.swift
[src-events]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Services/EventService.swift
[src-reports]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Services/ReportFacade.swift
[src-database]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Storage/LocalDatabase.swift
[src-publish]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Features/Publish/PublishViewModel.swift
[src-publish-service]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Services/PublishService.swift
[src-establishment]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Features/Establishment/EstablishmentViewModel.swift
[src-roles]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Features/Admin/AdminRolesViewModel.swift
[src-approvals]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Features/Admin/AdminApprovalsViewModel.swift
[src-performance-view]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Features/Performance/PerformanceView.swift
[src-performance]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Features/Performance/PerformanceViewModel.swift
[src-images]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Cache/FeedImageStore.swift
[src-content]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Storage/LocalContentService.swift
[src-content-store]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Storage/LocalContentStore.swift
[src-files]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Storage/FileStore.swift
[src-defaults]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Storage/UserDefaultsStore.swift
[src-connectivity]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Network/ConnectivityService.swift
[src-feed-cache]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Cache/FeedMemoryCache.swift
[src-filter-cache]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Cache/OfflineFilterCache.swift
[src-detail-cache]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Cache/DetailMemoryCache.swift
[src-panel-cache]: https://github.com/k-alvarezr/UniEat---iOS/blob/fb8854e06206a1e70413e26b56c0b52f9b2ac99d/UniEatApp/Cache/PanelMemoryCache.swift

[pr75]: https://github.com/k-alvarezr/UniEat---iOS/pull/75
[pr77]: https://github.com/k-alvarezr/UniEat---iOS/pull/77
[back-pr18]: https://github.com/EstebanRojas01/UniEat---iOS-Back/pull/18
[back-pr17]: https://github.com/EstebanRojas01/UniEat---iOS-Back/pull/17
[back-pr20]: https://github.com/EstebanRojas01/UniEat---iOS-Back/pull/20
[back-i19]: https://github.com/EstebanRojas01/UniEat---iOS-Back/issues/19
[back-api]: https://github.com/EstebanRojas01/UniEat---iOS-Back/blob/main/docs/api-v1.md
[pr78]: https://github.com/k-alvarezr/UniEat---iOS/pull/78
[pr80]: https://github.com/k-alvarezr/UniEat---iOS/pull/80
[pr82]: https://github.com/k-alvarezr/UniEat---iOS/pull/82
