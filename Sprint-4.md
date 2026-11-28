# Sprint 4: App Implementation and Definition

UniEat helps students near Universidad de los Andes compare the menus available right now and decide where to eat with little time and weak signal. This page is the Sprint 4 deliverable: one new feature, view and business question per teammate, each feature with its threading, storage, caching and connectivity strategies, one micro-optimization per teammate measured with a profiling tool, and the value proposition compared with what was built. [Sprint 3](../wiki/Sprint-3) remains the record of the previous sprint.

**Implementation snapshot: 27 November 2026.** Android `main` at `1cf5569`: 358 JVM unit tests pass (`./gradlew testDebugUnitTest`). Backend `main` at `025c8c4` with passing CI (BQ-17). iOS `main` at [`62ebcbc`][ios-final] with [passing CI][ci-ios-final]. Juan recorded 83/83 XCTest on iPhone with the same two profiling changes that are now merged (§11).

| Component | Repository / navigation | Scope of this page |
|---|---|---|
| iOS | [SwiftUI app][ios-repo] · [CI][ios-ci] | Mis reportes, Cuándo publicar, BQ-14 and BQ-16 evidence, profiling (§4–11) |
| Shared backend | [Supabase service][back-repo] · [CI][back-ci] | Auth, one PostgreSQL database, `api-v1` and the shared HTML dashboard with BQ-03, 04, 05, 08, 10, 12, 14, 16 and 17 |
| Android | [Kotlin app](https://github.com/cmolina12/UniEat-Android) | Mis reportes, Menús guardados, Favoritos and Cuándo publicar; BQ-02, BQ-17 and BQ-19; strategies and profiling (§4–11) |
| Coordination | [Public iOS Kanban][kanban] · [iOS Sprint 4 milestone][ios-milestone] · [Android Kanban](https://github.com/users/cmolina12/projects/4) · [Android Sprint 4 milestone](https://github.com/cmolina12/UniEat-Android/milestone/3) | Issues, owners, reviews and merge history (§12) |
### At a glance: Sprint 4 by author

| Author | New feature | New view | New BQ | Concurrency | Local storage | Caching | Connectivity |
|---|---|---|---|---|---|---|---|
| Juan Esteban | Student report history | Mis reportes, restaurant list and detail | **BQ-16** · Type 3 (§5) | Bounded `TaskGroup` | SwiftData 1:N and UserDefaults | LRU of two restaurant details | Offline list, detail and Por enviar |
| Kevin | Publication timing guidance | Cuándo publicar, under Mis métricas | **BQ-14** · Type 5 (2 + 4) (§5) | `async let` and SwiftData model actor | Dated snapshot by account | Persisted last response | Offline snapshot and reload on reconnect |
| Camilo | Mis reportes: what happened to each report the student sent (§4) | Mis reportes list and place detail (§4) | **BQ-17** · Type 3 (§5) | List on IO, first three places prefetched in parallel (§6) | Room tables, database 3 → 4 (§7) | `LruCache` of opened places, 10 entries, 60 s (§8) | Room copy, offline notices, reload on reconnect, "Por enviar" queue (§9) |
| Samuel | Saved menus with the `menu_save` event (§4) | Menús guardados (§4) | **BQ-02** · Type 1 (§5) | Mutex over save/remove, IO coroutines, background upload worker (§6) | Room table, database 2 → 3 (§7) | In-memory cache of the BQ-01 records, early exit on the saved feeds (§8) | Menús guardados offline, crash records queued and uploaded later (§9) |
| Juan José | Favorite restaurants (§4) | Favoritos tab (§4) | **BQ-19** · Type 4 (§5) | One IO coroutine for the Favoritos load (§6) | SharedPreferences for the favorites (§7) | Coil memory and disk cache for the restaurant photos (§8) | Favoritos offline with reload on reconnect (§9) |

## Contents

1. [Plan, ownership and integration](#1-plan-ownership-and-integration)
2. [Value proposition: initial vs delivered](#2-value-proposition-initial-vs-delivered)
3. [Feature inventory by sprint](#3-feature-inventory-by-sprint)
4. [New views and features per teammate](#4-new-views-and-features-per-teammate)
   - [Mirror apps: same features and views on iOS and Android](#mirror-apps-same-features-and-views-on-ios-and-android)
5. [Business questions](#5-business-questions)
6. [Multithreading strategies](#6-multithreading-strategies)
7. [Local storage strategies](#7-local-storage-strategies)
8. [Caching strategies](#8-caching-strategies)
9. [Eventual connectivity by feature](#9-eventual-connectivity-by-feature)
10. [Micro-optimizations measured with profiling](#10-micro-optimizations-measured-with-profiling)
11. [Verification and evidence register](#11-verification-and-evidence-register)
12. [Collaboration and repository practices](#12-collaboration-and-repository-practices)
13. [Ethics video](#13-ethics-video)

## 1. Plan, ownership and integration

**Deadline: 28 November 2026, 05:00 America/Bogota (10:00 UTC).** TODO (team).

### iOS: ownership and current status

**iOS evidence register · 27 November 2026.** [iOS `62ebcbc`][ios-final] · [Shared backend `025c8c4`][back-final] · [Device tests and captures](#11-verification-and-evidence-register).

| Owner | Sprint 4 implementation | Evidence / remaining work |
|---|---|---|
| Juan Esteban | Mis reportes, BQ-16 and date/JSON profiling | Issues [#83][i83], [#84][i84], [#85][i85], [#86][i86], [#87][i87], [#88][i88], [#89][i89], [#90][i90] · iOS [#91][pr91], [#92][pr92], [#94][pr94], [#98][pr98] · [BQ-16 backend][back-bq16] |
| Kevin | Cuándo publicar and BQ-14 | iOS [#95][i95] · [#97][pr97] · backend [#24][back-pr24] |
| Kevin · iOS profiling | Menús guardados and FoodArtwork merged after iPhone testing | [#99][pr99] / [#96][i96] · [#101][pr101] / [#100][i100] · [Juan's device record][ios-profile-record] |

### iOS: integrated changes and feedback corrections

| Integrated PRs | Result and reason |
|---|---|
| [#91][pr91] | Mis reportes views and feature folder names |
| [#92][pr92] | Relational local snapshot and history preferences |
| [#94][pr94] | Bounded prefetch, LRU, queued reports and reconnection |
| [#97][pr97] | Publication timing view and dated local copy |
| [#98][pr98] | Reused date formatters and off-main JSON decoding |
| [#99][pr99] · [`522c5ec`][merge99] | Deferred saved-menu rows with `LazyVStack` |
| [#101][pr101] · [`62ebcbc`][ios-final] | Reused the parsed image URL inside `FoodArtwork.body` |
| [Backend #24][back-pr24] · [BQ-16 backend][back-bq16] | Admin dashboard questions and the restaurant timing endpoint |

### iOS: changes after the Sprint 3 oral exam feedback

| Feedback received | Change made | Evidence |
|---|---|---|
| Feedback record pending confirmation by the team | Changes recorded this sprint: clearer feature names and student-only report submission | [iOS #91][pr91] · [iOS #94][pr94] · [API contract][api-contract] |

### Android: plan and ownership

Three students, one feature, one view and one BQ each. Every task is an issue assigned to its author in the [Android Sprint 4 milestone](https://github.com/cmolina12/UniEat-Android/milestone/3) and on the [Android Kanban](https://github.com/users/cmolina12/projects/4), with one branch and one pull request per deliverable, squash-merged into `main`.

| Owner | Sprint 4 implementation | Evidence / remaining work |
|---|---|---|
| Camilo | Mis reportes (Android mirror of the iOS view): list and place detail, Room copy (database 3 → 4), `LruCache` of places, parallel prefetch on IO, offline states and the "Por enviar" queue; BQ-17 with its backend function, HTML dashboard section and Rendimiento card; report actions only for students; micro-optimization of the event queue | Issues [#135](https://github.com/cmolina12/UniEat-Android/issues/135)–[#145](https://github.com/cmolina12/UniEat-Android/issues/145) · PRs [#146](https://github.com/cmolina12/UniEat-Android/pull/146)–[#153](https://github.com/cmolina12/UniEat-Android/pull/153) · [backend #26](https://github.com/EstebanRojas01/UniEat---iOS-Back/pull/26) |
| Samuel | Menús guardados: save a menu from the detail and list it offline (Room, `menu_save` event); BQ-02 crash telemetry with its upload and the Rendimiento card; micro-optimization of the BQ-01 records and the saved-feed lookup | Issues TODO · PRs TODO |
| Juan José | Favorite restaurants: heart in the menu detail, new Favoritos tab, BQ-19 `favorite` event, SharedPreferences, one IO coroutine, Coil cache, offline notice with reload on reconnect, micro-optimization of the Favoritos load | Issues [#118](https://github.com/cmolina12/UniEat-Android/issues/118), [#119](https://github.com/cmolina12/UniEat-Android/issues/119), [#120](https://github.com/cmolina12/UniEat-Android/issues/120), [#121](https://github.com/cmolina12/UniEat-Android/issues/121), [#122](https://github.com/cmolina12/UniEat-Android/issues/122), [#123](https://github.com/cmolina12/UniEat-Android/issues/123), [#125](https://github.com/cmolina12/UniEat-Android/issues/125), [#126](https://github.com/cmolina12/UniEat-Android/issues/126) · PRs [#128](https://github.com/cmolina12/UniEat-Android/pull/128), [#129](https://github.com/cmolina12/UniEat-Android/pull/129), [#130](https://github.com/cmolina12/UniEat-Android/pull/130), [#131](https://github.com/cmolina12/UniEat-Android/pull/131), [#132](https://github.com/cmolina12/UniEat-Android/pull/132), [#133](https://github.com/cmolina12/UniEat-Android/pull/133), all merged into `main` (`9dc5d1f`). Three issues were planned with a different approach than what was shipped (#119 Room → SharedPreferences, #120 parallel loads → one IO coroutine, #121 menu map → Coil photo cache); the simpler option was chosen each time and the PRs document the final one. |

#### Android: changes after the Sprint 3 oral exam feedback

| Feedback received | Change made | Evidence |
|---|---|---|
| TODO | TODO | TODO |

## 2. Value proposition: initial vs delivered
### Initial value proposition

Stated in [Sprint 1 §1.5](../wiki/Sprint-1#15-value-proposition) and [MS7 §1](../wiki/MS7#1-enhanced-value-proposition).

- **Students:** choose a food option that fits budget, diet, location and available time before travelling, with less effort gathering information and fewer unnecessary trips.
- **Establishments:** a channel to present current offers to students nearby, and publication performance (impressions, detail openings, reported arrivals) to see whether their posts attract attention.
- **Differentiation:** campus relevance, time-bounded publications, comparable prices and dietary information, location references and wait estimates in one decision flow.
- **Honesty about evidence:** estimates are labelled as estimates; missing information is shown as missing, never as zero.

### What the final app delivers

| Value proposition element | Implemented features | Business questions | Collected data |
|---|---|---|---|
| Decide under budget, diet, time and area | Feed "Hoy" with the five filters and backend ranking; "Elige por mí" with its explanation (iOS and Android) | BQ-03 | Filters of each feed request, `feed_impression` and `selection` events |
| Only valid information | Menus leave the feed when they expire, judged with the server clock; versioned detail with reported changes | BQ-04 | Publication versions, report categories and resolution |
| Know where to go | Location card with pin, entrance and walking distance; "¿Ya llegaste?" | BQ-05 | `location_open` events, location reports |
| Know how long the line is | Wait estimate with its evidence level; since Sprint 3 the minutes come from the measured wait ("Sí, llegué" to "Ya me atendieron") | BQ-06 | `arrival` events, reports with `observedWaitMinutes` |
| Keep the options being considered | Menús guardados (a menu) and Favoritos (a restaurant), both usable without signal | BQ-19 | `menu_save` and `favorite` events |
| Decide with weak or no signal | Saved feed copy with a 24 h limit, queued reports and events, offline notices, reload on reconnect | BQ-13, BQ-01 | Cache pilot visits, feed-load records |
| Restaurants see the effect of publishing | Publish tab, Rendimiento with metrics scoped to the restaurant | BQ-04, BQ-05 | Impressions, detail openings, reported arrivals |
| Aggregated demand for outside businesses | Admin dashboard and Rendimiento cards with area and restaurant rankings | BQ-12, BQ-15, BQ-19 (Type 4) | Aggregates from the events above |
| Know what happened to a report | Mis reportes on iOS and Android: each report with its status and who resolved it, also without signal | BQ-16, BQ-17 | Report status and resolution, opens of Mis reportes |
| A team that can find and fix failures | Feed-load telemetry and crash telemetry with admin cards | BQ-01, BQ-02 | Load records, crash records with screen, action, device, Android and app version |

### Revenue model and data

The model in [Sprint 1 §1.6](../wiki/Sprint-1#16-business-and-revenue-model) keeps discovery, reporting and basic publication free and proposes an optional monthly subscription for advanced analytics for establishments. The app collects what that paid report would be made of: impressions, detail openings, selections, reported arrivals, and saves and favorites by restaurant and area. Everything is aggregated by the backend and shown to admins in the dashboard; restaurants see only their own establishments. What is **not** built: a payment or subscription flow. What is **not** validated: willingness to pay or a price. The app shows that the data exists and can be aggregated, not that anyone would buy it.

### Differences from the initial proposition

- The wait estimate is no longer only a count of reports: since Sprint 3 it is measured from the student's arrival to being served.
- Saving a menu (iOS Sprint 2, Android Sprint 4) and saving a restaurant (Sprint 4) are not in the Sprint 1 statement. They came from the same need, deciding with little time, and they are the first signal of what students want to come back to.
- Offline behaviour became a feature of its own: what is shown without signal is dated, limited to 24 h and labelled, and what the student does offline is sent later.
- Reporting became a two-way loop: Mis reportes shows each student what happened to their reports, and BQ-17 checks whether that keeps them reporting. Without reports the menus go stale, so this protects the "only valid information" promise.
- Technical telemetry (BQ-01, BQ-02) was added for the team. It does not change what the student sees; it tells us where the app is slow or stops.
- Advanced paid analytics stay a hypothesis; the Type 4 questions are the closest implemented evidence.

## 3. Feature inventory by sprint

### iOS

| Feature | Sprint | Owner | Notes |
|---|---|---|---|
| Sign-in, registration, profile, establishment request and admin approvals/roles | Sprint 2 | iOS team | [Sprint 2 implementation](../wiki/Sprint-2) |
| Hoy, filters, Elige por mí, Guardados, selection and self-reported arrival | Sprint 2 | iOS team | Discovery, ranking and menu comparison · BQ-03 |
| Menu detail, validity and reports, queue estimate and insufficient-evidence states | Sprint 2 | iOS team | Publication and report history foundations · BQ-04 |
| Publish, edit and close menus, administration and restaurant metrics | Sprint 2 | iOS team | Approved establishments and role-aware presentation |
| Local navigation, compatible cached feeds and filters, report and event retry, publication drafts | Sprint 3 | iOS team | [Per-feature behavior and recovery](../wiki/Sprint-3#2-feature-inventory) |
| Controlled cache pilot, typical wait and analysis of unmet demand | Sprint 3 | Kevin / Juan Esteban | [BQ-08 and BQ-12](../wiki/Sprint-3#3-business-questions) |
| Mis reportes, restaurant details, filters, Por enviar and offline recovery | Sprint 4 | Juan Esteban | [#91][pr91], [#92][pr92], [#94][pr94] · [BQ-16][back-bq16] |
| Cuándo publicar, timed guidance, local snapshot and admin area benchmark | Sprint 4 | Kevin | [iOS #97][pr97] · [Backend #24][back-pr24] · BQ-14 |

### Android

| Feature | Sprint | Owner | Notes |
|---|---|---|---|
| Supabase login with validation and idle/loading/error/success states; demo entry when no backend is configured | Sprint 2 | Samuel | [PR #23](https://github.com/cmolina12/UniEat-Android/pull/23). Carried, see [Sprint 2](../wiki/Sprint-2) |
| Session management: persisted session, token refresh with a one-minute margin and a `Mutex`, local credentials always cleared on sign-out | Sprint 2 | Samuel | `SessionManager`. Carried |
| Profile from `GET /me` and role-adaptive tabs | Sprint 2 | Samuel | Retry on failure, no silent role assumption. Carried |
| Shake-to-refresh (accelerometer) | Sprint 2 | Samuel | Ignored while a load is running. Carried |
| "Menor fila" recommendation criterion | Sprint 2 | Samuel | An extra `RecommendationStrategy`, backend order as tie-breaker. Carried |
| BQ-01 feed-load instrumentation | Sprint 2 | Samuel | Load records buffered locally; abandoned loads separated from failures. Carried |
| Android base project, `ApiClient`, `MenuRepository`, navigation and theme | Sprint 2 | Camilo | Carried, see [Sprint 2](../wiki/Sprint-2) |
| Menu detail with the BQ-05 location card (view 03), GPS walking distance and arrival prompt, report a change (view 06) | Sprint 2 | Camilo | Carried |
| Session expiry in the detail, recommendation reason in the detail, platform attribution, `location_open` and BQ-05 card in Rendimiento | Sprint 2 | Camilo | Carried |
| Feed tab "Hoy" with the BQ-06 wait estimate (views 01 and 08) | Sprint 2 | Juan José | Menus in backend `rank-v1` order; each card shows restaurant, dish, price, area, the BQ-06 wait sticker, a near-expiry warning and the backend explanation. Empty, offline, server-error and expired-session states have their own screens. Carried, see [Sprint 2](../wiki/Sprint-2) |
| Filters sheet (view 02) | Sprint 2 | Juan José | Budget slider plus time, diet, area and payment chips, the five parameters `GET /feed` accepts; shared between the feed and "Elige por mí". Carried |
| Recommendation tab "Elige por mí" (view 04) | Sprint 2 | Juan José | Filter summary, interchangeable criteria (Strategy pattern), the recommended menu with its explanation and "Elegir otra opción". Carried |
| Live expiry with the server clock | Sprint 2 | Juan José | Menus disappear when their valid-until passes, judged with the server clock; stale responses are discarded when the filters change mid-request. Carried |
| Performance tab "Rendimiento" (view 10) | Sprint 2 | Juan José (tab), Camilo (BQ-05 card) | Metrics from `GET /performance` or `GET /restaurant/performance`, 7/28-day selector, insufficient-data notice and restricted state. Carried |
| Feed analytics events | Sprint 2 | Juan José | `feed_impression` once per menu per session and `selection` from the detail, through the shared `EventTracker` queue. Carried |
| BQ-13 cache pilot: opt-in in Perfil, two feed cache policies, one record per visit, upload, admin card | Sprint 3 | Samuel | Carried, see `docs/sprint3-samuel.md` in the Android repository |
| 24 h limit for the saved feed | Sprint 3 | Samuel | Carried |
| Login and sign-up aware of connectivity | Sprint 3 | Samuel | Carried |
| Offline report queue: a report made without signal waits in Room (`pending_reports`) and WorkManager sends it when the signal returns | Sprint 3 | Camilo | Carried, see [Sprint 3](../wiki/Sprint-3) |
| BQ-10 "No encontré el local" report and the BQ-10 card in Rendimiento | Sprint 3 | Camilo | Carried |
| Detail and Rendimiento without signal: `LruCache` of details, saved copy with its time, one result per period (`SparseArrayCompat`), offline states in Publicar, Perfil and Admin | Sprint 3 | Camilo | Carried |
| "Elegir este menú" turns into a confirmation and is counted once | Sprint 3 | Camilo | Carried, change after the Sprint 2 review |
| BQ-06 measured wait | Sprint 3 | Juan José | After "Sí, llegué" the arrival is saved; while it is fresh (45 min) the detail shows "Ya me atendieron", which computes the wait in whole minutes (1 to 45) and stores it as a pending report. Carried, see [Sprint 3](../wiki/Sprint-3) |
| Pending wait report | Sprint 3 | Juan José | Sent as a `long_line` report with `observedWaitMinutes` on the tap and again each time a detail opens until it goes through, with a Toast in both cases. Carried |
| "Elige por mí" pick cache | Sprint 3 | Juan José | The option already chosen for a position is reused instead of sorting the list again (`SparseArrayCompat`). Carried |
| "Menor fila" offline notice | Sprint 3 | Juan José | When the saved copy has no recent wait data, "Menor fila" falls back to the backend order and says so. Carried |
| Wait history and sent-reports log | Sprint 3 | Juan José | Each finished measurement goes to Room (`wait_history.db`) and each report that reached the server to a local log file; cleared on sign-out. Carried |
| BQ-15 card in Rendimiento (admin) | Sprint 3 | Juan José | Longest lines by campus area and price range, from the current feed. Carried |
| Menús guardados: "Guardar este menú" in the detail and a list in Perfil, offline, with the `menu_save` event | Sprint 4 | Samuel | New in Sprint 4 (§4). Android counterpart of the iOS saved menus |
| BQ-02 crash telemetry: last screen, preceding action, device, Android and app version; upload and Rendimiento card | Sprint 4 | Samuel | New in Sprint 4 (§5) |
| Micro-optimization of the BQ-01 records and the saved-feed lookup | Sprint 4 | Samuel | New in Sprint 4 (§10) |
| Mis reportes: places where the student reported and what happened to each report, with filters and a detail per place, also without signal | Sprint 4 | Camilo | New in Sprint 4 (§4), PRs [#147](https://github.com/cmolina12/UniEat-Android/pull/147)–[#151](https://github.com/cmolina12/UniEat-Android/pull/151). Android counterpart of the iOS Mis reportes |
| BQ-17: opens of Mis reportes, comparison in Rendimiento and in the HTML dashboard | Sprint 4 | Camilo | New in Sprint 4 (§5), [#152](https://github.com/cmolina12/UniEat-Android/pull/152), [backend #26](https://github.com/EstebanRojas01/UniEat---iOS-Back/pull/26) |
| Report actions only for students (the backend answers 403 to restaurants and admins) | Sprint 4 | Camilo | [#146](https://github.com/cmolina12/UniEat-Android/pull/146) |
| Cuándo publicar: publication timing guidance for restaurants, from Rendimiento, with a dated offline copy | Sprint 4 | Kevin | Android version of the iOS view, [#117](https://github.com/cmolina12/UniEat-Android/pull/117) |
| Micro-optimization of the analytics event queue | Sprint 4 | Camilo | New in Sprint 4 (§10), [#153](https://github.com/cmolina12/UniEat-Android/pull/153) |
| Favorite restaurants: heart in the detail and Favoritos tab with today's menu per restaurant | Sprint 4 | Juan José | New in Sprint 4, PRs [#128](https://github.com/cmolina12/UniEat-Android/pull/128) to [#133](https://github.com/cmolina12/UniEat-Android/pull/133) (§4) |

## 4. New views and features per teammate

| Teammate | New view (15 pts) | New feature (80 pts) | Strategies inside the feature |
|---|---|---|---|
| Juan Esteban | Mis reportes list and restaurant detail | Account-scoped history of student reports | Prefetch, SwiftData, preferences, LRU and offline outbox (§6–9) |
| Kevin | Cuándo publicar | Publication timing guidance per approved establishment | Concurrent fetch and disk read, dated local snapshot and reconnect (§6–9) |
| Camilo | Mis reportes list and place detail (`MyReportsScreen`, `ReportedPlaceScreen`) | Mis reportes: what happened to each report the student sent, grouped by place, with Todos / En revisión / Resueltos filters | Parallel prefetch on IO (§6), Room (§7), `LruCache` (§8), offline states, reload on reconnect and the "Por enviar" queue (§9) |
| Samuel | Menús guardados (`SavedMenusScreen`) | Saved menus: "Guardar este menú" in the menu detail, the list in Perfil, `menu_save` event | Mutex and IO coroutines (§6), Room (§7), offline list and queued events (§9) |
| Juan José | Favoritos tab (`FavoritesScreen`) | Favorite restaurants: heart in the menu detail, list with today's menu per restaurant, `favorite` event for BQ-19 | One IO coroutine (§6), SharedPreferences (§7), Coil image cache (§8), offline notice and reload on reconnect (§9) |

### Juan Esteban: Mis reportes

- Student route · **Perfil → Mis reportes → restaurant**. Counts, status filters, restaurant detail and Por enviar.
- `GET /me/reports/places` returns restaurant summaries and `GET /me/reports/places/:id` returns the detail for a restaurant. Both use the authenticated account's latest 100 reports. `POST /reports` accepts students.
- [Views and view models][report-history-code] · [API contract][api-contract] · [Physical captures](#11-verification-and-evidence-register).

<img src="assets/sprint4-ios/mis-reportes/01-lista-con-red.png" width="230" alt="Mis reportes list with filters"> <img src="assets/sprint4-ios/mis-reportes/02-filtro-en-revision.png" width="230" alt="Mis reportes filtered by En revisión"> <img src="assets/sprint4-ios/mis-reportes/03-detalle-restaurante.png" width="230" alt="Reports of one restaurant">

Juan Esteban's iPhone captures show 16 reports across four restaurants, the En revisión filter and the Hornitos City U report history.

### Kevin: Cuándo publicar

- Restaurant route · **Mis métricas → Cuándo publicar**. Approved establishments, 28-day publication windows, exposure sample, opening rate and dated offline copy.
- Admin benchmark by area in the shared dashboard. The in-app answer covers the signed-in owner's approved establishments.
- [View and model][timing-code] · [iOS #97][pr97] · [Backend #24][back-pr24].

<img src="assets/sprint4-ios/cuando-publicar/01-con-red.png" width="230" alt="Cuándo publicar online">

In the Mis Carnes demo, the 10:00–12:00 window shows a 71% opening rate and 24 exposures. The 00:00–08:00 and 16:00–24:00 windows show insufficient sample.

### Camilo: Mis reportes

From **Perfil → Ver mis reportes** a student sees the places where they reported, with a count per status (in review, confirmed, dismissed), and can filter with *Todos*, *En revisión* or *Resueltos*. Opening a place lists every report sent there: its kind, the menu and version, the wait minutes or the note, the status (*En revisión*, *Confirmado por la comunidad*, *Confirmado por un administrador*, *Descartado* or *Registrado*) and the dates. Reports made without signal show in a *Por enviar* section until the queue sends them.

It is the Android counterpart of the iOS Mis reportes (Juan Esteban): same endpoints (`GET /me/reports/places` and `/me/reports/places/:id`) and the same wording for each status. Only students see it, because only students can report; the same rule hides "Reportar un cambio" for restaurants and admins ([#146](https://github.com/cmolina12/UniEat-Android/pull/146)).

Why it makes sense: until now a student reported a price change or a closed place and never heard back. Seeing that the report was confirmed, and by whom, is what makes reporting again worth it; BQ-17 (§5) measures whether it does.

Files: `ui/myreports/MyReportsScreen.kt`, `MyReportsViewModel.kt`, `ReportedPlaceScreen.kt`, `ReportedPlaceViewModel.kt`, `MyReportsPresentation.kt`; `data/myreports/MyReportsRepository.kt`, `ReportHistory.kt` (Room), `ReportedPlaceCache.kt` (LRU); `core/model/MyReports.kt`. PRs [#147](https://github.com/cmolina12/UniEat-Android/pull/147) (view), [#148](https://github.com/cmolina12/UniEat-Android/pull/148) (storage), [#149](https://github.com/cmolina12/UniEat-Android/pull/149) (connectivity), [#150](https://github.com/cmolina12/UniEat-Android/pull/150) (cache), [#151](https://github.com/cmolina12/UniEat-Android/pull/151) (threads). Tests: `MyReportsViewModelTest`, `ReportHistoryStoreTest`, `ReportedPlaceCacheTest`. Checked on an Android emulator against the shared backend with a student account.

<img src="assets/sprint4-android/mis-reportes-lista.png" width="240" alt="Mis reportes list with filters"> <img src="assets/sprint4-android/mis-reportes-local.png" width="240" alt="Reports of one place">

### Samuel: Menús guardados

A student saves the menu they are looking at with "Guardar este menú" in the detail and finds it again in **Perfil → Ver mis menús guardados**. Each row shows the restaurant, the dish title, the lowest price, the area, "Hasta HH:MM" or "Posiblemente vencido", and when it was saved; tapping opens the detail, which uses the saved copy of the feed when there is no signal. A saved menu can be removed from the list or from the same button in the detail.

It is the Android counterpart of the iOS saved menus (Kevin, Sprint 2) and sends the same `menu_save` event when a menu is added. It is different from Juan José's Favoritos: the heart in the detail saves the *restaurant* and stays after the menu expires; this button saves *that day's menu*, so the list is cleaned up when a menu ended more than a day ago, and it keeps at most 50.

Why it makes sense: a student compares options during a short break and decides a few minutes later, often with weak signal; the menu they were considering should not depend on the connection at that moment.

Files: `data/saved/BookmarkedMenu.kt` (Room entity, DAO and migration), `data/saved/SavedMenus.kt` (repository), `ui/saved/SavedMenusViewModel.kt` and `SavedMenusScreen.kt` (list, button and the entry in Perfil), the button in `ui/detail/MenuDetailScreen.kt`, the `MENU_SAVE` kind in `data/analytics/EventTracker.kt`. Unit tests: `SavedMenusTest` (8). Tested on the Android emulator and on TODO (physical device and Android version). TODO: screenshots of the button, the list and the list without signal.

### Juan José: Favorite restaurants

A student marks a restaurant as favorite from the menu detail (a heart next to the title) and finds it later in a new Favoritos tab. The tab lists the saved restaurants with their area and, if the restaurant published a menu today, the menu title, the lowest price and the photo; tapping the card opens the detail. It is different from the iOS saved menus of Sprint 2: what is saved is the restaurant, not one day's menu, so the entry stays after the menu expires and the next day it says whether the place published again.

Why it makes sense: students eat at the same two or three places, and today the only way to find them again is to scroll the feed every day. The feature also feeds BQ-19 (§5): each saved favorite queues a `favorite` event, which the backend will count once it accepts that kind.

Files: `data/local/Favorites.kt` (storage), `ui/favorites/FavoritesViewModel.kt` and `FavoritesScreen.kt` (tab), the heart in `ui/detail/MenuDetailScreen.kt` and `MenuDetailViewModel.toggleFavorite`, and the `FAVORITE` kind in `data/analytics/EventTracker.kt`. PRs [#128](https://github.com/cmolina12/UniEat-Android/pull/128) (feature and event), [#129](https://github.com/cmolina12/UniEat-Android/pull/129) (storage), [#130](https://github.com/cmolina12/UniEat-Android/pull/130) (coroutine), [#131](https://github.com/cmolina12/UniEat-Android/pull/131) (cache), [#132](https://github.com/cmolina12/UniEat-Android/pull/132) (connectivity), [#133](https://github.com/cmolina12/UniEat-Android/pull/133) (micro-optimization). Unit tests: 307 passing. Tested on a Samsung Galaxy A32 (Android 13).

<img src="assets/sprint4-android/favoritos-corazon.png" width="210" alt="Heart in the menu detail"> <img src="assets/sprint4-android/favoritos-lista.png" width="210" alt="Favoritos tab with today's menus">

### Mirror apps: same features and views on iOS and Android

The apps are mirror apps: each Sprint 4 feature and view must exist on both platforms. The iOS subgroup has two students and the Android subgroup three. Each of the five new features exists on both platforms: the two iOS features have an Android version (Mis reportes by Camilo, Cuándo publicar by Kevin), and the three Android features have an iOS version (favorites by Kevin; saved menus existed on iOS since Sprint 2).

| Feature / view | iOS (owner) | Android (owner) | Status |
|---|---|---|---|
| Mis reportes (list and restaurant detail) | Juan Esteban | Camilo | Done, [#147](https://github.com/cmolina12/UniEat-Android/pull/147)–[#151](https://github.com/cmolina12/UniEat-Android/pull/151); same endpoints and status wording |
| Cuándo publicar (restaurants, from Rendimiento / Mis métricas) | Kevin | Kevin | Done, [#117](https://github.com/cmolina12/UniEat-Android/pull/117); same endpoint, dated offline copy per account |
| Favorite restaurants (heart and Favoritos tab) | Kevin | Juan José | Done |
| Saved menus (button in the detail and list in Perfil) | Kevin (Sprint 2) | Samuel | Done; Android sends the same `menu_save` event |

## 5. Business questions

The identifiers come from [Sprint 1 §6](../wiki/Sprint-1#6-business-questions). Each student's Sprint 4 question is different from their Sprint 2 and Sprint 3 questions.

### iOS: question, author, type and rationale

| BQ | Author / type | Answer, relevance and status |
|---|---|---|
| BQ-04 | Juan / Type 2 / Sprint 2 | Publication validity, version and reported changes. [Sprint 3 evidence](../wiki/Sprint-3#3-business-questions) |
| BQ-12 | Juan / Type 4 / Sprint 3 | Unmet demand by search combination. [Sprint 3 pipeline](../wiki/Sprint-3#bq-12-pipeline-and-definitions) |
| **BQ-16** | **Juan / Type 3 / Sprint 4** | Report resolution by discrepancy type, community and admin. Feature-analysis follow-up to the original BQ-07 topic. [SQL and tests][back-bq16] |
| **BQ-14** | **Kevin / Type 5 (2 + 4) / Sprint 4** | Publication-time guidance for the owner and a benchmark by zone. [Sprint 1 definition](../wiki/Sprint-1#bq-14--publication-timing-guidance-and-benchmarks) · [Shipped changes][back-pr24] |

### BQ-16 pipeline and definitions

- `community_reports` → `bq16_snapshot` → `/admin/dashboard` → BQ-16 in the shared dashboard.
- 7 or 28 days. Discrepancies for sold-out dishes, price or location, grouped by status and who resolved them. Minimum sample of five. Wait reports are tracked separately.
- Review priorities include report categories and the distribution of community and administrative resolutions.
- [Backend implementation][back-bq16] · [Dashboard source][dashboard-code] · [Dashboard setup][dashboard-setup]. The admin dashboard capture is pending.

### BQ-14 pipeline and definitions

- Feed impressions and detail openings → `bq14_snapshot` → `/restaurant/publication-timing` and `/admin/dashboard` → Cuándo publicar in iOS and area benchmark in the shared dashboard.
- Latest 28 days, Bogotá time. Initial publication versions with an observable first hour define the cohort. The opening rate uses unique opening session-publication pairs among eligible exposed pairs. Each window needs five distinct exposed sessions.
- [API contract][api-contract] · [Owner view on iPhone](assets/sprint4-ios/cuando-publicar/01-con-red.png) · [Mis Carnes demonstration data][back-base] · [Dashboard source][dashboard-code]. The admin dashboard capture is pending.

### Android: question, author, type and rationale

| BQ | Author / type | Answer, relevance and status |
|---|---|---|
| BQ-01 | Samuel / Type 1 / Sprint 2 | Over seven days, which connection type, device model and OS version have the highest feed-loading failure rates and slowest request-to-render times? Load records are kept on the phone, uploaded in the background, and shown to admins in Rendimiento. Unchanged in Sprint 4 apart from the micro-optimization of §10. |
| BQ-13 | Samuel / Type 5 / Sprint 3 | In a controlled pilot, how do feed-rendering time and the share of sessions that end without a selection differ between the cache-enabled and the online-only group? Opt-in pilot in Perfil. Unchanged in Sprint 4. |
| **BQ-02** | **Samuel / Type 1 / Sprint 4** | Over the last seven days, which screens and preceding actions had the highest crash rates per 1,000 sessions visiting those screens, by device model, Android version and app version? Type 1 because it is technical diagnosis for the team, not information shown to a student. It is different from BQ-01 (Sprint 2, how the feed loads) and BQ-13 (Sprint 3, whether the cache changes decisions): BQ-01 says where the app is slow, BQ-02 says where it stops. Status: the app records, queues and uploads crashes and shows the answer in Rendimiento to admins; the shared ingestion and the summary endpoint are pending in the backend (see the pipeline below). |
| **BQ-17** | **Camilo / Type 3 / Sprint 4** | Among students who sent at least one report in the last 7 or 28 days, do those who opened Mis reportes report more often than those who did not? Type 3 because it evaluates a feature (showing students what happened to their reports) and decides whether to keep investing in it, for example by notifying when a report is resolved. Different from BQ-05 (Sprint 2) and BQ-10 (Sprint 3). Status: the app records the opens and shows the card ([#152](https://github.com/cmolina12/UniEat-Android/pull/152)); the function, the `bq17` field of the dashboard endpoint and the HTML section are merged ([backend #26](https://github.com/EstebanRojas01/UniEat---iOS-Back/pull/26)). |
| BQ-06 | Juan José / Type 2 / Sprint 2 | How long would a student wait in line, and how reliable is that estimate? Shown on the feed card and the detail as "~N min de fila" only with 3 or more reports, the newest within 30 minutes; since Sprint 3 the minutes come from the measured wait ("Sí, llegué" to "Ya me atendieron"). Unchanged in Sprint 4. |
| BQ-15 | Juan José / Type 4 / Sprint 3 (replaces BQ-11) | Right now, which combinations of campus area and price range have the longest lines? Card in Rendimiento for admins, grouped in the app over the current feed. Unchanged in Sprint 4. |
| **BQ-19** | **Juan José / Type 4 / Sprint 4** | Over the last 30 days, which restaurants did most students save as favorite, and in which campus area are they? Type 4 because the answer is an aggregate report for food businesses outside the app (which places and areas attract students), like BQ-11, BQ-12 and BQ-15. Different from BQ-06 (Sprint 2) and BQ-15 (Sprint 3). Status: the Android app queues and uploads the `favorite` event ([#128](https://github.com/cmolina12/UniEat-Android/pull/128), merged)([#124](https://github.com/cmolina12/UniEat-Android/issues/124)). |

#### BQ-17 pipeline and definitions (Camilo)

Question: among the students who sent at least one report in the last 7 or 28 days, do those who opened Mis reportes report more often than those who did not? The Sprint 1 questions still open did not fit this sprint (BQ-09 needs a pilot with restaurant owners, BQ-11 needs dish categories the database does not have), so BQ-17 is a new Type 3 question about the feature built here.

```mermaid
flowchart LR
    O[Mis reportes opens<br/>first load only] -->|GET /me/reports/places?opened=1| V[(report_history_views)]
    R[Reports from the detail<br/>or the offline queue] -->|POST /reports| C[(community_reports)]
    V --> F["bq17_snapshot(7 or 28)"]
    C --> F
    F --> D[GET /admin/dashboard · bq17]
    D --> H[HTML dashboard<br/>every 3 s]
    D --> A[Rendimiento card<br/>admins]
```

1. **Opens.** Event rows must belong to a menu (`interaction_events.publication_id` is not null), and opening Mis reportes is not about a menu, so the server records the open: the app adds `?opened=1` only on the first load of the screen. Reloads after reconnecting, *Reintentar* and the queue sending do not count. If storing the open fails, the list still answers (same rule as the feed telemetry).
2. **Groups.** Students with at least one report in the period, split by whether they opened Mis reportes in it. Per group: students, reports, students with more than one report, that share, and reports per student.
3. **Aggregation.** `bq17_snapshot(p_days)` in PostgreSQL (7 or 28, anything else is a validation error); shares are `null` with no students, so 0 % never looks like a result. Only the API can run it.
4. **Visualization.** Section "BQ-17" in the shared HTML dashboard and a card in Android Rendimiento, both from the same `bq17` of `GET /admin/dashboard`. Android requests BQ-05 and BQ-17 in that one call. With fewer than 5 students in a group the shares are shown but not read as an answer.

It is observational: it shows whether opening the view goes together with reporting again, not that the view causes it (a student who reports a lot may also check more). Tests: pgTAP `bq17_report_history.test.sql` (groups, repeat share, 7 vs 28 days, validation, privileges), two dashboard tests and the Android tests in [#152](https://github.com/cmolina12/UniEat-Android/pull/152).

#### BQ-19 pipeline and definitions (Juan José)

Question: in the last 30 days, which restaurants were saved as favorite by the most students, and in which area are they?

Origin: BQ-19 is a new question, not one of the fourteen in [Sprint 1 §6](../wiki/Sprint-1#6-business-questions). Juan José's Sprint 1 questions were BQ-09 (Type 3, a pilot comparing a structured and a free-text publication form) and BQ-11 (Type 4, replaced by BQ-15 in Sprint 3 because dishes have no category). BQ-09 needs two form variants and a pilot with restaurant owners, which could not run in this sprint, so the question was built on the new favorites feature instead. With BQ-12 and BQ-15 the project now has three Type 4 questions.

It is Type 4 because its value is for businesses outside the app: a ranking of which restaurants and areas students save tells a food business where and what kind of place attracts them. It is not shown to a student while using the app, and it does not diagnose anything technical.

Pipeline, same five layers as the other BQs and the same database. The first three rows are in `main` ([#124](https://github.com/cmolina12/UniEat-Android/issues/124)).

| Layer | What |
|---|---|
| Data source | The Android app. When the student taps the heart, `MenuDetailViewModel.toggleFavorite` sends an event of kind `favorite` with the menu and version shown in the detail, through the existing `EventTracker` queue ([#128](https://github.com/cmolina12/UniEat-Android/pull/128)). |
| Ingestion | `POST /events/batch`, the same endpoint as `feed_impression`, `selection` and `arrival`. It validates the token, the menu version and the kind, and ignores duplicates by `eventId`. Today it rejects `favorite` as an unsupported kind and the app's uploader drops the event, so nothing is stored yet. ([#124](https://github.com/cmolina12/UniEat-Android/issues/124)). |
| Storage | The `interaction_events` table in PostgreSQL (Supabase), one row per event. |
| Processing | A SQL function `bq19_snapshot()` on demand, like `bq16_snapshot`: filters `favorite` events of the last 30 days, joins each menu publication to its establishment, and counts distinct students per restaurant, ordered from most to least.([#124](https://github.com/cmolina12/UniEat-Android/issues/124)). |
| Presentation | The shared admin dashboard (`GET /admin/dashboard` and `dashboard/index.html`), a new BQ-19 section next to BQ-12, BQ-14 and BQ-16. ([#124](https://github.com/cmolina12/UniEat-Android/issues/124)). |

Everything runs on Supabase. An event is stored when it arrives and the function is computed when the dashboard asks; there is no nightly batch.

Definitions: a favorite counts once per student and restaurant, so tapping the heart twice does not inflate the count; removing a favorite is not sent, so the question reads "saved at least once in the last 30 days". Every restaurant with at least one save is listed with its number of students, so a small sample is visible as small numbers instead of an empty section.

#### BQ-02 pipeline and definitions (Samuel)

Question: over the last seven days, which screens and preceding actions had the highest crash rates per 1,000 sessions visiting those screens, segmented by device model, Android version and app version?

Origin: BQ-02 is one of the fourteen questions of [Sprint 1 §6.1](../wiki/Sprint-1#61-type-1--app-telemetry) and its data source is D02 (crash and navigation records collected through mobile instrumentation). It is Type 1: the answer is a ranked list of failure points for the developers, not something shown to a student.

Pipeline, same five layers as the other BQs:

| Layer | What | Status |
|---|---|---|
| Data source | The Android app. An `OnDestinationChangedListener` in `UniEatNavHost` records the last screen and the screens each session visited; the existing event tracker is decorated so the last tracked event (`selection`, `location_open`, `menu_save`…) is the preceding action; an uncaught-exception handler writes a crash record to disk before the system's handler runs. | In the app |
| Ingestion | `POST /telemetry/crashes` with `{ platform, crashes[], sessions[] }`, idempotent by `crashId` and `sessionId`. `WorkManager` sends it when there is network, in batches of 100, with exponential backoff; nothing is marked as sent until the server accepts it. | Client done; endpoint pending in the backend |
| Storage | Two PostgreSQL tables in the shared Supabase project, one row per crash and one per session, with the platform so iOS can use the same tables. | Pending |
| Processing | On the phone, `CrashTelemetry.buildReport` computes the answer for this device. In the backend, a SQL function `crash_summary(days)` will compute it for all devices with the same definition. | Phone done; backend pending |
| Presentation | A BQ-02 card in Rendimiento for admins, in the same request that loads the other cards. If the server cannot be reached or the endpoint is not deployed, the card shows this device's crashes and says "Solo este dispositivo". | In the app |

Definitions:

- **Crash:** an uncaught exception on any thread. Only the exception class is stored, never the message or the stack trace, which may contain data about the student.
- **Screen:** the navigation destination open when the exception happened (`Feed`, `Detail`, `Saved`…).
- **Preceding action:** the last tracked event before the crash; `screen_open` if the student only opened the screen, `app_start` if nothing happened yet.
- **Session:** the life of the app process. Each session stores the screens it visited the first time it opens each one, so a session that is killed still counts.
- **Rate:** crashes of a group divided by the sessions that visited that screen on the same device model, Android version and app version, times 1,000. The denominator is never smaller than the number of crashes.
- **Period:** the last seven days; records older than eight days are deleted on the phone.
- **Reading small samples:** each group shows its crashes and its sessions next to the rate, so one crash among three sessions (333 per 1,000) is visibly a small sample.

## 6. Multithreading strategies

> Per app, at least one new feature must implement multithreading, at least one local storage and every functionality eventual connectivity.

### iOS: Juan Esteban

| Where | Strategy | Scope (which thread) | Why |
|---|---|---|---|
| [`ReportHistoryViewModel`][report-history-code] | Parent task plus `TaskGroup`, up to 3 detail requests at once | MainActor view model, async URLSession requests, `for await` results | Prefetches offline details and cancels old work when the account or list changes. |

### iOS: Kevin

| Where | Strategy | Scope (which thread) | Why |
|---|---|---|---|
| [`PublicationTimingViewModel`][timing-code] | Starts remote fetch with `async let` while reading the last copy | MainActor presentation, async network I/O and SwiftData model actor for local work | Can show the dated copy before the network result. Account generation and request ID guard application of old results. |

### Android

#### Camilo

| Where | Strategy | Scope (which thread) | Why |
|---|---|---|---|
| `MyReportsViewModel.load` ([#151](https://github.com/cmolina12/UniEat-Android/pull/151)) | `viewModelScope.launch` on Main, the request inside `withContext(io)`, the state set back on Main | Request on IO; `_state` changes only on Main | The main thread never waits for the network; the previous load is cancelled, so two loads never mix. |
| `MyReportsViewModel.afterLoad` ([#151](https://github.com/cmolina12/UniEat-Android/pull/151)) | Nested coroutines on IO after the list shows: one child saves the list in Room, and one `async` per place fetches the first three in parallel (`awaitAll`); each child catches its own error | `viewModelScope.launch(io)` | Opening those places is then instant (memory) and works without signal (Room), and the list does not wait for it. Three 1 s requests take 1 s, not 3 (test on the virtual clock). |
| `ReportHistoryStore` ([#148](https://github.com/cmolina12/UniEat-Android/pull/148)) | `withContext(Dispatchers.IO)` on every read and write | IO | Room must never run on the main thread. |
| `PerformanceViewModel.load` ([#152](https://github.com/cmolina12/UniEat-Android/pull/152)) | One more `async` child for `GET /admin/dashboard`; the BQ-05 child awaits it | IO | One request brings BQ-05 and BQ-17 instead of two calls to the same endpoint. |
| Carried from Sprint 3 | Rendimiento requests in parallel, report queue on IO, `ReportFlushWorker`, `Mutex` in `FileOfflineStore` | See [Sprint 3](../wiki/Sprint-3) | |

#### Samuel

| Where | Strategy | Scope (which thread) | Why |
|---|---|---|---|
| `SavedMenus.toggle` | `Mutex` around "is it saved? then add or remove" | Any caller; the work runs inside `withContext(Dispatchers.IO)` | Two quick taps cannot both read "not saved" and add twice or cancel each other. Test: `twoQuickTapsLeaveTheMenuAddedThenRemoved`. |
| `SavedMenus` and the list | Coroutines with dispatchers: writes on IO; Room exposes a `Flow`; `SavedMenusViewModel` turns it into a `StateFlow` with `stateIn(WhileSubscribed(5 s))` | IO for Room; the screen collects on Main | The main thread never waits for the disk, and the list updates by itself when the detail button changes it. |
| `CrashUploadWorker` | Background worker (`CoroutineWorker`) with a network constraint | WorkManager thread; disk reads inside `withContext(IO)` | The upload runs outside any screen and survives the app closing. |
| `CrashTelemetry` | A single lock (`synchronized`) over the crash and session files | The crash handler (any thread), the navigation listener (Main) and the worker (IO) | The three write the same files; the lock stops one from overwriting another. Plain blocking I/O is deliberate: the handler runs on a dying thread, and a coroutine launched there would not finish before the process ends. |
| `PerformanceViewModel.load` | A seventh `async` for the BQ-02 card (seven requests in parallel in total) | IO, child of the load coroutine | The dashboard waits for the slowest request, not the sum; a failure in the BQ-02 request leaves the rest of the dashboard intact. |
| Carried from Sprints 2 and 3: `SessionManager` `Mutex`, `CachePilot` `Mutex` | See `docs/sprint3-samuel.md` | | |

#### Juan José

| Where | Strategy | Scope (which thread) | Why |
|---|---|---|---|
| Carried from Sprint 3: `WaitMeasurementViewModel` | Three `async` reads awaited together in `finishMeasurement` (arrival, menu id, version); `tryAgain` on `Dispatchers.IO` with `withContext(Dispatchers.Main)` for the Toast; `Mutex` around the check-then-write of the arrival cache; sixth parallel `async` for the BQ-15 card in `PerformanceViewModel` | IO for DataStore, Room and network; Main only for the Toast; `viewModelScope` | Unchanged, see [Sprint 3 §4](../wiki/Sprint-3) |
| `FavoritesViewModel.load()` ([#130](https://github.com/cmolina12/UniEat-Android/pull/130)) | One coroutine with one dispatcher: `viewModelScope.launch(Dispatchers.IO)`. Inside it the feed is requested from the server, the favorites are read from SharedPreferences and the rows are built; then the state is set. | `viewModelScope`, so the work lives as long as the ViewModel and is cancelled when the ViewModel is cleared. `Dispatchers.IO` because the body does network (`GET /feed`) and disk (SharedPreferences). The state is a `StateFlow`, which is thread-safe, so it is updated from IO and the screen collects it on Main. | It keeps network and disk off the main thread with the least code. A previous `loadJob` is cancelled before starting a new one, so an old answer never overwrites a newer one when the user switches tabs fast. |

## 7. Local storage strategies

### iOS: Juan Esteban

| Data | Store | Lifetime / isolation | Why |
|---|---|---|---|
| Restaurant summaries and reports | SwiftData 1:N, `ReportedRestaurantRecord` and `UserReportRecord` | By user, detail rows cascade with the restaurant | Restore list and detail offline. |
| Selected filter and last sync | UserDefaults, `ReportHistoryPreferences` | By user, cleared at sign-out | Restore the filter and show the synchronized date. |
| Pending reports | Existing SwiftData report outbox | By account until completion | Render Por enviar and retry eligible reports. |

### iOS: Kevin

| Data | Store | Lifetime / isolation | Why |
|---|---|---|---|
| Last publication timing response | SwiftData `PublicationTimingRecord`, one dated snapshot per account | Newer responses replace the copy. Revoked access clears it. | Owners can open their last timing evidence offline. |

[Local content model, actor and service][ios-storage] · [Publication timing storage tests][ios-tests].

### Android

#### Camilo

| Data | Store | Lifetime / isolation | Why |
|---|---|---|---|
| Mis reportes list: one row per place with its counts | Room table `reported_places` in `unieat.db`; database version 3 → 4 with `MIGRATION_3_4`, which only creates the new tables ([#148](https://github.com/cmolina12/UniEat-Android/pull/148)) | Replaced in one transaction on each answer; deleted on sign-out | Relational: a place has many reports, and the list reads only the places. The migration keeps the reports waiting for signal, Samuel's pilot visits and saved menus (checked by installing over version 3). |
| Reports of each place | Room table `my_reports`, indexed by `establishmentId` | Replaced per place; a place that leaves the list takes its reports with it | The detail of a place reads only its rows. |
| Analytics event queue (Sprint 2, changed in Sprint 4) | App-private file `analytics/pending-events.jsonl`, one event per line (it was one JSON array) | Up to 1,000 events and 7 days; the old file is converted once on update | Adding an event appends one line (§10). |
| Carried from Sprint 3: `pending_reports` (Room), drafts and lists in files, Rendimiento copies, chosen period (DataStore) | See [Sprint 3](../wiki/Sprint-3) | | |

#### Samuel

| Data | Store | Lifetime / isolation | Why |
|---|---|---|---|
| Saved menus: one row per menu (id, restaurant, title, area, lowest price, valid-until, saved-at) | Room table `bookmarked_menus` in `unieat.db`; database version 2 → 3 with `MIGRATION_2_3` (`data/saved/BookmarkedMenu.kt`, `data/local/UniEatDatabase.kt`) | Survives closing the app. Cleared on sign-out in `AppContainer`, so one account's menus never show for the next one. Bounded to 50, and a menu that ended more than 24 h ago is removed when the list opens. | A list that is added to, removed from, ordered by date and observed as a `Flow`: one statement each, and the screen follows it with no refresh code. The migration keeps pending reports and pilot visits on phones that already had version 2. |
| Crash records and session visits | App-private JSON files `analytics/crash-telemetry.json` and `analytics/session-visits.json` (`data/telemetry/CrashTelemetry.kt`) | Eight days; records are marked as uploaded, not deleted, until they age out. No message or stack trace. | The crash handler needs a synchronous write that finishes before the process dies, which Room with coroutines does not guarantee. The data is small and append-mostly. |
| Carried from Sprints 2 and 3: BQ-01 load records, pilot visits (Room), pilot consent (DataStore), Supabase session (DataStore) | See `docs/sprint3-samuel.md` | | |

#### Juan José

| Data | Store | Lifetime / isolation | Why |
|---|---|---|---|
| Carried from Sprint 3: current arrival and pending measurement | DataStore Preferences `unieat_wait_measurement` (`WaitMeasurementStore.kt`) | One of each at a time; cleared on sign-out | A few scalar values with no relations. See [Sprint 3 §4](../wiki/Sprint-3) |
| Carried from Sprint 3: wait history | Room `wait_history.db`, table `wait_records` (`WaitHistory.kt`) | One row per finished measurement; cleared on sign-out | Its own database, so the team's `unieat.db` needs no migration |
| Carried from Sprint 3: sent reports log | App-private file `wait_reports.log` (`SentReportsLog.kt`) | One line per report that reached the server; cleared on sign-out | Append-only record of what was actually sent |
| Favorite restaurants: one entry per restaurant, key = establishment id, value = `name\|area` | SharedPreferences file `favorites` (`MODE_PRIVATE`), class `Favorites` in `data/local/Favorites.kt` ([#129](https://github.com/cmolina12/UniEat-Android/pull/129)). Written with `edit().putString().apply()`, so the write does not block the main thread (course slides on `apply()` vs `commit()`). | Survives closing the app and rebooting. Cleared on sign-out in `AppContainer`, so one account's favorites never show for the next one. | A student has a handful of favorites and the only reads are listing them and checking one key to draw the heart, so a small key-value file is enough and needs no schema, DAO or migrations. The name and area are stored because the feed only brings restaurants that published today; with them the list can still say "Hoy no ha publicado menú". |

## 8. Caching strategies

> Per app, at least one new feature must implement caching; this is optional for subgroups of two students (iOS).

### iOS: Juan Esteban

| Cache | Structure and parameters | Decision | Measurement |
|---|---|---|---|
| [`ReportedRestaurantMemoryCache`][report-cache-code] | Dictionary and recency order, capacity 2, account + restaurant key, no TTL | Memory → local store → server. Cleared on account changes. | [#94][pr94] and [cache tests][ios-tests]. |

### iOS: Kevin

- Publication timing fallback · One dated last response in SwiftData per account (§7). A new remote result may refresh it on reconnect.
- [Existing image, detail and filter cache policies](../wiki/Sprint-3#6-caching-policies). The FoodArtwork draft in §10 reuses a URL value within the view and uses the existing image loader.

### Android

#### Camilo

| Cache | Structure and parameters | Decision | Measurement |
|---|---|---|---|
| Places of Mis reportes already opened ([#150](https://github.com/cmolina12/UniEat-Android/pull/150)) | `androidx.collection.LruCache<String, Entry>` keyed by `establishmentId`, **10 entries**, an entry is **fresh for 60 s**; one per process in `AppContainer`, emptied on sign-out | Access order, so the place opened longest ago leaves first. A student rarely reported in more than a handful of places (the server keeps their 100 newest reports), and a status only changes when a report is resolved, so reopening a place within a minute uses memory and skips the request; an older entry is drawn at once and refreshed. Order: memory → Room → server | `ReportedPlaceCacheTest` (eviction order, freshness, sign-out) and a ViewModel test: reopening within a minute makes no request |
| Carried from Sprint 3: details `LruCache` (20), one Rendimiento result per period (`SparseArrayCompat`) | See [Sprint 3](../wiki/Sprint-3) | | |

#### Samuel

| Cache | Structure and parameters | Decision | Measurement |
|---|---|---|---|
| In-memory copy of the BQ-01 load records | `List<FeedLoadRecord>?` in `FeedLoadTelemetry`, filled on the first read and replaced after each successful write; every access holds the same `Mutex` | Before, every operation (append, render, upload check, mark as sent) read and decoded the whole JSON file and wrote it back. Now the file is decoded once per process. The list is replaced, never mutated, and the cache is updated only after the write succeeds, so a failed write never leaves memory ahead of the disk. | §10 |
| Saved feed lookup for the offline detail | `FileFeedCache.findMenu`: files sorted newest first, files whose text does not contain the menu id are skipped, and the search stops at the first match | A saved menu opened without signal is found in the newest saved feed that has it; the older ones are not decoded. | §10 |
| Saved menus as a local copy | Room table `bookmarked_menus` (§7) | Not a cache with eviction: it is what the student chose to keep. Its limits (50 rows, 24 h after the menu ended) bound its size. | n/a |
| Carried from Sprint 3: 24 h limit of the saved feed, two feed cache policies | `FeedCachePolicy.kt` | See `docs/sprint3-samuel.md` | |

#### Juan José

| Cache | Structure and parameters | Decision | Measurement |
|---|---|---|---|
| Carried from Sprint 3: arrivals `LruCache` | `androidx.collection.LruCache<String, Long>(20)` in `AppContainer`, key = menu id, value = arrival time, 0L when none; 20 because the campus has few restaurants | Emptied with `evictAll()` whenever an arrival is saved or cleared; protected by a `Mutex` because the look-up and the store are two steps | See [Sprint 3 §6](../wiki/Sprint-3) |
| Carried from Sprint 3: "Elige por mí" picks | `SparseArrayCompat<DailyMenu>` in `RecommendScreen`, key = `index % menus.size`, created with `remember(content.menus, strategy)` | Reused while the list and the criterion are the same; emptied when either changes | Logcat `PickCache` hit/miss |
| Restaurant photos in the Favoritos cards | Coil (`io.coil-kt:coil-compose` 2.7.0, already in the app) through the shared `FoodArtwork` composable, which uses `AsyncImage` ([#131](https://github.com/cmolina12/UniEat-Android/pull/131)). No custom `ImageLoader` is configured anywhere in the app, so Coil's default one is used; it keeps a memory cache and a disk cache keyed by the photo URL. On the test phone the disk cache is the folder `cache/image_cache` inside the app's data. | The photo is downloaded once; coming back to the tab reads it from memory, and after closing the app it comes from disk, so the list does not download the same photos every day. No custom `ImageLoader`: the defaults (memory cache sized as a share of the app's heap, disk cache under the app's cache folder) are enough for a few favorites. | On the Galaxy A32, `cache/image_cache` had the photo files after the first load (one `.0` metadata file and one `.1` image file per photo, 25 to 54 KB each). Opening the Favoritos tab again added no new files, so the photo came from the cache. |

## 9. Eventual connectivity by feature

### iOS: Juan Esteban

| View | Online | Offline | Recovery |
|---|---|---|---|
| Mis reportes list | Fetch list and prefetch details | Show local rows, filters and last synced timestamp | Refresh list and details. |
| Restaurant report detail | Memory/local copy followed by authenticated remote response | Open cached report history | Reload when connectivity returns. |
| Por enviar | Send pending reports through the report facade | Save to the account's outbox and keep visible in the list | Retry eligible reports and remove acknowledged items. |

<img src="assets/sprint4-ios/mis-reportes/04-sin-red-por-enviar.png" width="230" alt="Offline list with Por enviar"> <img src="assets/sprint4-ios/mis-reportes/05-detalle-sin-red.png" width="230" alt="Offline restaurant detail"> <img src="assets/sprint4-ios/mis-reportes/06-reconexion-reporte-enviado.png" width="230" alt="After reconnecting the pending report was sent">

The local list and restaurant detail stayed accessible in airplane mode. After reconnecting, Por enviar cleared and the total increased from 16 to 17.

### iOS: Kevin

| View | Online | Offline | Recovery |
|---|---|---|---|
| Cuándo publicar | Load timings for approved establishments | View the dated snapshot, or show that an initial fetch is needed | Refresh timing, update the copy and apply permission changes. |

<img src="assets/sprint4-ios/cuando-publicar/02-sin-red-copia.png" width="230" alt="Cuándo publicar offline copy">

The offline Mis Carnes copy shows its date and retains the publication windows from the online view. The [automated regression][timing-offline-test] also covers refreshing on reconnect and clearing the copy if access is revoked.

[Existing iOS offline behavior by view](../wiki/Sprint-3#5-eventual-connectivity-by-feature) · [Current offline tests][ios-tests].

### Android

#### Camilo

| View | Online | Offline | Recovery |
|---|---|---|---|
| Mis reportes (list) | The list from the server, saved in Room. | The saved list with "Sin conexión · copia guardada el … · se actualiza sola cuando vuelva la señal". Never loaded with signal: a "Sin conexión" card that says so, never the generic error. | Reloads by itself when the signal returns (`ConnectivityMonitor`). |
| A place | Its reports from the server, saved in memory and Room. | Its saved reports with the same notice; the first three places are prefetched, so they are usually there. A place never opened: its own message. | Reloads by itself when the signal returns. |
| Reports made without signal | Sent at once. | Listed under "Por enviar (n)" from the Room queue, with "Pendiente de enviar". | WorkManager sends them; when one leaves the queue the list is asked again, so it shows with its status. |
| BQ-17 card in Rendimiento | Requested with the dashboard. | Shown from the saved copy of Rendimiento with its time, like the other cards. | Reloads with the dashboard. |

Checked on an Android emulator with Wi-Fi and data off: the list opened from Room after closing the app, a place never opened showed its own message, and turning Wi-Fi back on loaded it without touching anything ([#149](https://github.com/cmolina12/UniEat-Android/pull/149)).

#### Samuel

| View | Online | Offline | Recovery |
|---|---|---|---|
| Menús guardados (list) | The saved menus are listed from the phone. | The same list, with the notice "Sin conexión · tu lista está en el teléfono". Nothing is requested, so there is nothing to wait for. | The notice disappears by itself when the signal returns (`ConnectivityMonitor.online`). |
| "Guardar este menú" in the detail | Saves the menu locally and queues the `menu_save` event. | Works the same: the menu is written to Room and the event waits in the disk-backed event queue. | `EventFlushWorker` uploads the queue when there is a connection; the server ignores repeated `eventId`. |
| Opening a saved menu | The detail loads from the server and replaces the saved copy. | The detail uses the last saved copy of the feed and says when it was saved. If no saved feed has it, the detail says there is no connection instead of showing an empty screen. | Reloads with the signal. |
| A crash, with or without signal | n/a | The record is written to disk before the process ends. | `CrashUploadWorker` runs only with network, retries with a 30 s exponential backoff, and the server ignores repeated ids. |
| BQ-02 card in Rendimiento (admin) | Requested with the dashboard. | If the server cannot be reached or the endpoint is not deployed, the card shows this device's crashes and says "Solo este dispositivo". | Shows all devices when the summary answers. |
| Login, feed, detail, BQ-01 and BQ-13 cards, cache pilot | As documented in `docs/sprint3-samuel.md` | | |

#### Juan José

| View | Online | Offline | Recovery |
|---|---|---|---|
| Carried from Sprint 3: "Ya me atendieron" in the detail | Measurement sent as a `long_line` report on the tap. | Arrival and minutes saved on the phone (DataStore); the report stays pending with the Toast "Sin señal: tu medición quedó guardada y se enviará al abrir un menú con conexión". | Retried on the tap and each time a detail opens with signal. See [Sprint 3 §5](../wiki/Sprint-3) |
| Carried from Sprint 3: "Elige por mí" with "Menor fila" | Backend order with wait data. | Saved copy plus the notice "Sin conexión y sin datos de fila recientes en esta copia: te mostramos el orden normal". | The notice goes away when the list reloads with signal |
| Carried from Sprint 3: BQ-15 card | Requested with the dashboard. | Not saved offline; the card does not appear. | Comes back when the dashboard reloads with signal |
| Favoritos tab ([#132](https://github.com/cmolina12/UniEat-Android/pull/132)) | The saved restaurants are listed with today's menu from `GET /feed`. | The list still shows, because the favorites live in SharedPreferences, with the notice "Sin conexión. Tus favoritos están guardados en el teléfono. Los menús de hoy aparecen cuando vuelva la señal." Each card says "No sabemos si publicó menú hoy" instead of pretending there is no menu. | `FavoritesViewModel` collects the app's `ConnectivityMonitor.online` flow; when the signal comes back and the list is showing an error, it calls `load()` by itself and the menus and photos appear without any tap. The screen also calls `load()` each time it comes to the front, subject to the 60 s skip of §10. |
| Heart in the menu detail | Saves the favorite and queues the `favorite` event. | Works the same: the favorite is written locally, and the event waits in the existing disk-backed event queue. | The queue is uploaded by the existing `EventFlushWorker` when there is a connection. Until the backend accepts the kind `favorite` ([#124](https://github.com/cmolina12/UniEat-Android/issues/124)), the server answers with a validation error and the uploader drops the event, so BQ-19 starts counting only once that change is deployed. |

<img src="assets/sprint4-android/favoritos-sin-conexion.png" width="210" alt="Favoritos offline"> <img src="assets/sprint4-android/favoritos-reconexion.png" width="210" alt="Favoritos after the signal came back">

## 10. Micro-optimizations measured with profiling

> TODO (team, 40 pts): one per teammate, each with profiling evidence before and after, and the code that supports it.

### iOS: Juan Esteban

| Evidence | Juan Esteban's profiling record · [iOS #98][pr98] |
|---|---|
| Problem | A formatter per parsed date and JSON decoding in MainActor while report detail requests were in flight. |
| Setup | iPhone 16 Pro · iOS 27.2.1 · Release · base `695f580`, measured branch `eedc6f7` · Time Profiler and Allocations · about 50 seconds through Perfil → Mis reportes → four restaurants. |
| Change | Two fixed ISO 8601 formatters and JSON decoding off MainActor. [Diff][pr98-files] |
| Dates, Main Thread Weight | [821 ms before](assets/sprint4-ios/profiling/01-antes-fechas-main.png) · [242 ms with reused formatters](assets/sprint4-ios/profiling/03-despues1-fechas-main.png) · [27 ms after both changes](assets/sprint4-ios/profiling/05-despues6-fechas-main.png) |
| JSON, Main Thread Weight | [835 ms before](assets/sprint4-ios/profiling/02-antes-json-main.png) · [255 ms with reused formatters](assets/sprint4-ios/profiling/04-despues1-json-main.png) · [32 ms after both changes](assets/sprint4-ios/profiling/06-despues6-json-main.png) |
| JSON, final run across threads | [289 ms across all threads](assets/sprint4-ios/profiling/07-despues6-json-todos-los-hilos.png), including 32 ms on Main Thread. |
| Separate device microbenchmark | Three runs with a 100-report response, 35.4–35.6 ms → 7.0–7.1 ms of decoding per response. |

<details>
<summary>Before and after · Time Profiler captures</summary>

**Date parsing**, before and after.

<img src="assets/sprint4-ios/profiling/01-antes-fechas-main.png" width="430" alt="Date parsing baseline, Main Thread Weight of 821 milliseconds"> <img src="assets/sprint4-ios/profiling/05-despues6-fechas-main.png" width="430" alt="Date parsing after both changes, Main Thread Weight of 27 milliseconds">

**JSON decoding**, before and after.

<img src="assets/sprint4-ios/profiling/02-antes-json-main.png" width="430" alt="JSON decoding baseline, Main Thread Weight of 835 milliseconds"> <img src="assets/sprint4-ios/profiling/06-despues6-json-main.png" width="430" alt="JSON decoding after both changes, Main Thread Weight of 32 milliseconds">

</details>

### iOS: Kevin

Juan Esteban measured both changes on **27 November 2026**, using an **iPhone 16 Pro**, **iOS 27.2.1** and a **Release** build. The comparison used one 50-second recording per build in Instruments with the SwiftUI template and View Body Updates. The route scrolled Hoy and Menús guardados from top to bottom and back. The baseline was [`79a3a25`][ios-base]. The second build applied the two PR diffs together.

| View and change | Before · View Body Updates | After both diffs · View Body Updates | Observation |
|---|---|---|---|
| `SavedMenusView` · defer row creation via `LazyVStack` · [PR #99 diff][pr99-files] | 160 updates · 4.11 ms total | 128 updates · 3.16 ms total | This run recorded 20% fewer updates and 23% less time in this view. |
| `FoodArtwork` · reuse the parsed photo URL within a view update · [PR #101 diff][pr101-files] | 48 updates · 1.20 ms total | 41 updates · 1.32 ms total | No detectable performance gain in this comparison. |

The single manual recording per build shows a preliminary reduction for Guardados. Repeat recordings with each diff isolated would establish its contribution and the run-to-run variation. The values are accumulated time in each SwiftUI view body during the route.

[Juan's device profiling record][ios-profile-record] includes the method, raw table values and comparison views. The original Instruments recordings are held by Juan. The two PRs were reviewed, squash-merged and passed [CI on iOS main][ci-ios-final].

### Android

#### Camilo

| | Description |
|---|---|
| Problem | `EventQueue.add()` (the analytics queue from Sprint 2) re-encoded the whole queue to JSON and rewrote the file for every event. Offline the queue keeps up to 1,000 events, so every feed impression, detail open or selection paid a write that grows with the queue. |
| Profiling tool and scenario | Perfetto system trace (the engine of Android Studio's System Trace), with a trace section `EventQueue.write` around each disk write, added in its own commit so both builds are traced the same way. Android emulator, offline, 500 events already queued (synthetic, deleted after each run and never sent); launch the app and open and close a menu detail 10 times. Three runs per build, analyzed with Perfetto's trace processor. Traces: [before](assets/sprint4-android/profiling/event-queue-before.pftrace) and [after](assets/sprint4-android/profiling/event-queue-after.pftrace) (open them at ui.perfetto.dev and search `EventQueue.write`). |
| Before | Median per write 843 ms, 328 ms and 38 ms; total write time 3,207 ms (4 writes), 1,224 ms (3) and 704 ms (12). |
| Change | `data/analytics/EventQueue.kt` ([#153](https://github.com/cmolina12/UniEat-Android/pull/153)): the queue is stored as JSON Lines, so `add` appends one line (`file.appendText(encode(event) + "\n")`) and the file is rewritten only when events leave (upload, trim, expiry). The old JSON array file is read once, rewritten as lines and deleted. A line cut by a crash in the middle of an append is dropped and the file cleaned, instead of losing the whole queue as a damaged array did before. |
| After | Median per write 4.4 ms, 4.1 ms and 1.4 ms; total write time 13.9 ms (3 writes), 46.8 ms (4) and 28.1 ms (12). |
| Conclusion | In the run with the same number of writes (12), the write work went from 704 ms to 28 ms, about 25 times less, and it no longer grows with the queue. The writes run on IO, so this is CPU and disk work saved (and battery), not frame time. Absolute times are high because it is a debuggable emulator build; the comparison is the same scenario on both builds. Tests: appending keeps the old content and adds one line, the old format is converted, a cut line is dropped. |

```
before3.pftrace: writes=12 total=703.8 ms median=38.28 ms p90=83.82 ms max=164.51 ms
after3.pftrace:  writes=12 total=28.1 ms  median=1.37 ms  p90=2.94 ms  max=11.68 ms
```

#### Samuel

| | Description |
|---|---|
| Problem | Two paths decoded more JSON than needed. (1) `FeedLoadTelemetry` read and decoded the whole BQ-01 file, and rewrote it, on every operation: opening "Hoy" appends a record, marks the render, checks what is pending and marks what was sent. (2) `FileFeedCache.findMenu`, used when a menu detail opens without signal, decoded every saved feed file until it found the menu, whether it was the newest or not. |
| Profiling tool and scenario | Android Studio Profiler, CPU (Find CPU hotspots), on a physical device TODO, same device and conditions before and after, five runs each, median. Scenario A: open "Hoy" 20 times. Scenario B: open a saved menu without signal with 10 saved feeds on disk. Measured: time and number of calls in `readFile` / `decodeFromString`. |
| Before | TODO (`main`: calls and CPU time for scenario A; time for scenario B; screenshot `antes-*.png`) |
| Change | `FeedLoadTelemetry.kt` and `FileFeedCache.kt`. `private var cache: List<FeedLoadRecord>? = null` · `private fun readUnsafe() = cache ?: readFile().also { cache = it }` · in `writeUnsafe`, after `file.writeText(...)`: `cache = records`. In `findMenu`: `dir.listFiles().orEmpty().sortedByDescending { it.lastModified() }.firstNotNullOfOrNull { file -> ... if (!text.contains(id)) null else decode ... }`. |
| After | TODO (`feat/samuel-sprint4`: same measurements; screenshot `despues-*.png`) |
| Conclusion | TODO (fill in with the measured change). Why it is safe: only `FeedLoadTelemetry` writes that file and every access holds the same `Mutex`; the cache is replaced after a successful write, never mutated. Tests: `FileFeedCacheTest` (the newest copy wins; files without the menu are skipped). |

#### Juan José

| | Description |
|---|---|
| Problem | Every time the Favoritos tab comes to the front, `FavoritesViewModel.load()` runs again (it is called from a `LifecycleResumeEffect`) and sends a new `GET /feed?refresh=auto`, even if the tab was opened two seconds ago. Switching tabs a few times downloads the same feed over and over. |
| Profiling tool and scenario | Network traffic of the app on a Samsung Galaxy A32 (Android 13, Wi-Fi), measured with `adb shell dumpsys netstats --poll` and `dumpsys netstats detail` (bytes and packets of the app's uid before and after the scenario; a 30 s idle control gave 0 bytes; script and raw numbers in `sprint 4/micro-optimizacion`). Scenario: open Favoritos 5 times in a row going through Perfil, 4 s on Favoritos each time. The same scenario is visible in the Android Studio Profiler, Network view (course slides, pages 21 and 35), since the app's HTTP client is Ktor over OkHttp; its screenshots are the two TODO files below. |
| Before | 5 requests, one per opening. `dumpsys netstats`, three runs: 28 984 B, 29 032 B and 29 543 B received, about 5.8 KB per request. TODO: `antes-profiler.png` (Android Studio Network view, 5 `feed` rows). |
| Change | `FavoritesViewModel.kt` ([#133](https://github.com/cmolina12/UniEat-Android/pull/133)): remember when the last successful load finished (`lastLoadedAt`) and, if the list is already shown without error and less than 60 s went by, `load()` returns without touching the network. `private var lastLoadedAt = 0L` · in `load()`: `if (current is Content) { if (current.error == null) { if (System.currentTimeMillis() - lastLoadedAt < 60_000) return } }` · after setting the state: `lastLoadedAt = System.currentTimeMillis()`. |
| After | 1 request for the same 5 openings. `dumpsys netstats`, three runs: 5 721 B, 5 728 B and 6 184 B received. TODO: `despues-profiler.png` (Android Studio Network view, 1 `feed` row). |
| Conclusion | Same screen and data with 4 of 5 requests removed, about 80 % less traffic for the scenario (29 KB to 5.7–6.2 KB), and the tab opens from the state in memory instead of showing a spinner. A failed or offline result never causes a skip, because the check only applies when `error == null`, so the reconnect reload of §9 keeps working. The cost is that a menu published in the last minute can take up to 60 s to show in Favoritos. |

## 11. Verification and evidence register

| Check | Result | Evidence |
|---|---|---|
| iOS physical XCTest · iPhone 16 Pro, iOS 27.2.1 | Juan reported 81/81 on `695f580`, 83/83 on the `eedc6f7` measurement branch, and 83/83 with both #99 and #101 applied to `79a3a25`. | [iOS #97][pr97] · [iOS #98][pr98] · [#99 approval][review99] · [#101 approval][review101] · [Device record][ios-profile-record] |
| Final commits and CI | iOS `main` [`62ebcbc`][ios-final] contains the two tested patches. Shared backend `main` at [`025c8c4`][back-final]. | [Final iOS CI][ci-ios-final] · [Final backend CI][ci-back-final] · [Contract][api-contract] |
| Menús guardados and FoodArtwork | The physical device comparison recorded lower overall view body time for Guardados and no detectable gain for FoodArtwork. Both PRs passed simulator CI. | [§10 comparison](#10-micro-optimizations-measured-with-profiling) · [#99 CI][ci99] · [#101 CI][ci101] |
| Mis reportes | Six iPhone captures show the list, filter, detail, offline list with Por enviar, offline detail and the pending report sent after reconnecting. | [§4](#4-new-views-and-features-per-teammate) · [§9](#9-eventual-connectivity-by-feature) · [#94][pr94] |
| Cuándo publicar | Two iPhone captures show online timings and the dated copy offline for the Mis Carnes demo. | [§4](#4-new-views-and-features-per-teammate) · [§9](#9-eventual-connectivity-by-feature) · [iOS #97][pr97] · [Backend #24][back-pr24] |
| BQ-14 and BQ-16 admin dashboard | Source and backend evidence linked. Live admin captures pending. | [§5](#5-business-questions) · [Dashboard setup][dashboard-setup] |
| Samuel: unit tests of Menús guardados and BQ-02 | Done: `./gradlew :app:testDebugUnitTest` on `feat/samuel-sprint4`, BUILD SUCCESSFUL, 0 failures | `SavedMenusTest` (8), `CrashTelemetryTest` (9), `FileFeedCacheTest` |
| Samuel: Menús guardados work without signal (Android) | Done | §9 |
| Samuel: Menús guardados survive closing the app and the database migrates from version 2 to 3 (Android) | Done | §7 |
| Samuel: a real crash appears in the BQ-02 card (Android) | Done | §5 |
| Android unit tests on the final `main` (`1cf5569`) | 358 tests, 0 failures (`./gradlew testDebugUnitTest`, run locally; the Android repo has no CI) | PRs [#128](https://github.com/cmolina12/UniEat-Android/pull/128) to [#133](https://github.com/cmolina12/UniEat-Android/pull/133), [#134](https://github.com/cmolina12/UniEat-Android/pull/134), [#146](https://github.com/cmolina12/UniEat-Android/pull/146) to [#153](https://github.com/cmolina12/UniEat-Android/pull/153), [#117](https://github.com/cmolina12/UniEat-Android/pull/117) |
| Favorites survive closing the app (Android) | Saved Subway Uniandes, force-stopped the app, reopened: still listed with today's menu; `shared_prefs/favorites.xml` contains the entry | §7, `favoritos-lista.png` |
| Favoritos offline and reconnect (Android) | Wi-Fi and data off: list shown with the offline notice; back on: list reloaded by itself with photo and menu | §9 screenshots |
| Favoritos network traffic before and after the micro-optimization (Android) | 29 KB → 5.7–6.2 KB for 5 openings, three runs each | §10 |
| Camilo: Mis reportes against the shared backend (Android) | Done: student account on an Android 15 emulator; the list, filters and place detail match the account's reports, including "No encontré el local" | §4 screenshots, [#147](https://github.com/cmolina12/UniEat-Android/pull/147) |
| Camilo: database 3 → 4 keeps the existing data (Android) | Done: installed over the version 3 build; `unieat.db` opened as version 4 with every old table intact and the two new tables filled | §7, [#148](https://github.com/cmolina12/UniEat-Android/pull/148) |
| Camilo: Mis reportes without signal and on reconnect (Android) | Done: Wi-Fi and data off, app closed: list from Room with its time; a place never opened showed its own message; Wi-Fi on: it loaded by itself | §9, [#149](https://github.com/cmolina12/UniEat-Android/pull/149) |
| Camilo: BQ-17 aggregation | Done: pgTAP test of `bq17_snapshot` (groups, repeat share, 7 vs 28 days, validation, privileges) and dashboard tests pass in the backend CI | [backend #26](https://github.com/EstebanRojas01/UniEat---iOS-Back/pull/26) |
| Camilo: event queue micro-optimization | Done: Perfetto traces before and after, three runs each | §10, [#153](https://github.com/cmolina12/UniEat-Android/pull/153) |
| Kevin's Cuándo publicar on Android | Done: demo restaurant account; the 8 establishments with their slots; without signal the dated copy | [#117](https://github.com/cmolina12/UniEat-Android/pull/117) |

## 12. Collaboration and repository practices

> TODO (team): evidence for the co-evaluation multipliers (repository management and collaboration practices).
| Practice | iOS / shared backend | Android |
|---|---|---|
| Milestone and issues | [iOS Sprint 4 milestone][ios-milestone] · Juan Esteban [#83][i83]–[#90][i90] · Kevin [#95][i95], [#96][i96], [#100][i100] | [Android Sprint 4 milestone](https://github.com/cmolina12/UniEat-Android/milestone/3) · Juan José: issues [#118](https://github.com/cmolina12/UniEat-Android/issues/118) to [#127](https://github.com/cmolina12/UniEat-Android/issues/127), one per deliverable · Samuel: issues [#N](https://github.com/cmolina12/UniEat-Android/issues/N) to [#M](https://github.com/cmolina12/UniEat-Android/issues/M), one per deliverable · Camilo: issues [#135](https://github.com/cmolina12/UniEat-Android/issues/135) to [#145](https://github.com/cmolina12/UniEat-Android/issues/145), one per deliverable |
| Kanban board | [Public iOS Kanban][kanban] | [Android Kanban](https://github.com/users/cmolina12/projects/4) |
| Pull requests, review and squash merge | Merged [#91][pr91], [#92][pr92], [#94][pr94], [#97][pr97], [#98][pr98] and [backend #24][back-pr24] · Juan Esteban approved [#97][pr97], [#99][pr99] and [#101][pr101]. The latter two were squash-merged as [522c5ec][merge99] and [62ebcbc][ios-final]. | Juan José: one branch and one PR per strategy, [#128](https://github.com/cmolina12/UniEat-Android/pull/128), [#129](https://github.com/cmolina12/UniEat-Android/pull/129), [#130](https://github.com/cmolina12/UniEat-Android/pull/130), [#131](https://github.com/cmolina12/UniEat-Android/pull/131), [#132](https://github.com/cmolina12/UniEat-Android/pull/132), [#133](https://github.com/cmolina12/UniEat-Android/pull/133) · Samuel: [#N](https://github.com/cmolina12/UniEat-Android/pull/N) (`feat/samuel-sprint4`) · Camilo: one branch and one PR per deliverable, squash-merged, [#146](https://github.com/cmolina12/UniEat-Android/pull/146), [#147](https://github.com/cmolina12/UniEat-Android/pull/147), [#148](https://github.com/cmolina12/UniEat-Android/pull/148), [#149](https://github.com/cmolina12/UniEat-Android/pull/149), [#150](https://github.com/cmolina12/UniEat-Android/pull/150), [#151](https://github.com/cmolina12/UniEat-Android/pull/151), [#152](https://github.com/cmolina12/UniEat-Android/pull/152), [#153](https://github.com/cmolina12/UniEat-Android/pull/153) and [backend #26](https://github.com/EstebanRojas01/UniEat---iOS-Back/pull/26) |
| Commits by each teammate | [Juan Esteban](https://github.com/k-alvarezr/UniEat---iOS/commits/main?author=EstebanRojas01) · [Kevin](https://github.com/k-alvarezr/UniEat---iOS/commits/main?author=k-alvarezr) | Juan José: [commits](https://github.com/cmolina12/UniEat-Android/commits/main?author=juanjomurillo12) · Samuel: [commits](https://github.com/cmolina12/UniEat-Android/commits/main?author=srozen-ai) · Camilo: [commits](https://github.com/cmolina12/UniEat-Android/commits/main?author=cmolina12) |

## 13. Ethics video

TODO (link)

[ios-repo]: https://github.com/k-alvarezr/UniEat---iOS
[ios-ci]: https://github.com/k-alvarezr/UniEat---iOS/actions
[back-repo]: https://github.com/EstebanRojas01/UniEat---iOS-Back
[back-ci]: https://github.com/EstebanRojas01/UniEat---iOS-Back/actions
[kanban]: https://github.com/users/k-alvarezr/projects/2/views/7
[ios-milestone]: https://github.com/k-alvarezr/UniEat---iOS/milestone/5
[i83]: https://github.com/k-alvarezr/UniEat---iOS/issues/83
[i84]: https://github.com/k-alvarezr/UniEat---iOS/issues/84
[i85]: https://github.com/k-alvarezr/UniEat---iOS/issues/85
[i86]: https://github.com/k-alvarezr/UniEat---iOS/issues/86
[i87]: https://github.com/k-alvarezr/UniEat---iOS/issues/87
[i88]: https://github.com/k-alvarezr/UniEat---iOS/issues/88
[i89]: https://github.com/k-alvarezr/UniEat---iOS/issues/89
[i90]: https://github.com/k-alvarezr/UniEat---iOS/issues/90
[pr91]: https://github.com/k-alvarezr/UniEat---iOS/pull/91
[pr92]: https://github.com/k-alvarezr/UniEat---iOS/pull/92
[pr94]: https://github.com/k-alvarezr/UniEat---iOS/pull/94
[pr97]: https://github.com/k-alvarezr/UniEat---iOS/pull/97
[pr98]: https://github.com/k-alvarezr/UniEat---iOS/pull/98
[pr98-files]: https://github.com/k-alvarezr/UniEat---iOS/pull/98/files
[pr99]: https://github.com/k-alvarezr/UniEat---iOS/pull/99
[pr101]: https://github.com/k-alvarezr/UniEat---iOS/pull/101
[i95]: https://github.com/k-alvarezr/UniEat---iOS/issues/95
[i96]: https://github.com/k-alvarezr/UniEat---iOS/issues/96
[i100]: https://github.com/k-alvarezr/UniEat---iOS/issues/100
[ci99]: https://github.com/k-alvarezr/UniEat---iOS/actions/runs/46052247202
[ci101]: https://github.com/k-alvarezr/UniEat---iOS/actions/runs/46056864036
[ios-base]: https://github.com/k-alvarezr/UniEat---iOS/commit/79a3a25
[ios-final]: https://github.com/k-alvarezr/UniEat---iOS/commit/62ebcbcb8a36c7faeef1a6647aac3086eb4e8d2d
[ci-ios-final]: https://github.com/k-alvarezr/UniEat---iOS/actions/runs/46089978835
[merge99]: https://github.com/k-alvarezr/UniEat---iOS/commit/522c5ec3826ad73c602cd58f824a7d3c7eddec65
[pr99-files]: https://github.com/k-alvarezr/UniEat---iOS/pull/99/files
[pr101-files]: https://github.com/k-alvarezr/UniEat---iOS/pull/101/files
[review99]: https://github.com/k-alvarezr/UniEat---iOS/pull/99#pullrequestreview-6094743180
[review101]: https://github.com/k-alvarezr/UniEat---iOS/pull/101#pullrequestreview-6094744579
[ios-profile-record]: ../wiki/Sprint-4-iOS-Profiling-Result
[back-base]: https://github.com/EstebanRojas01/UniEat---iOS-Back/commit/00ba2e3
[back-final]: https://github.com/EstebanRojas01/UniEat---iOS-Back/commit/025c8c406b00aaa27fba5febf707360931fc35cd
[ci-back-final]: https://github.com/EstebanRojas01/UniEat---iOS-Back/actions/runs/46080098111
[back-pr24]: https://github.com/EstebanRojas01/UniEat---iOS-Back/pull/24
[back-bq16]: https://github.com/EstebanRojas01/UniEat---iOS-Back/commit/809d1fb
[api-contract]: https://github.com/EstebanRojas01/UniEat---iOS-Back/blob/00ba2e3/docs/api-v1.md
[dashboard-code]: https://github.com/EstebanRojas01/UniEat---iOS-Back/blob/00ba2e3/dashboard/index.html
[dashboard-setup]: https://github.com/EstebanRojas01/UniEat---iOS-Back/blob/025c8c4/dashboard/README.md
[report-history-code]: https://github.com/k-alvarezr/UniEat---iOS/tree/79a3a25/UniEatApp/Features/ReportHistory
[timing-code]: https://github.com/k-alvarezr/UniEat---iOS/tree/79a3a25/UniEatApp/Features/PublicationTiming
[ios-storage]: https://github.com/k-alvarezr/UniEat---iOS/tree/79a3a25/UniEatApp/Storage
[ios-tests]: https://github.com/k-alvarezr/UniEat---iOS/tree/79a3a25/UniEatAppTests
[timing-offline-test]: https://github.com/k-alvarezr/UniEat---iOS/blob/62ebcbc/UniEatAppTests/OfflineScreenTests.swift#L133-L171
[report-cache-code]: https://github.com/k-alvarezr/UniEat---iOS/blob/79a3a25/UniEatApp/Cache/ReportedRestaurantMemoryCache.swift
