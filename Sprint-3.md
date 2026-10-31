# Sprint 3: Implementation, connectivity and analytics

UniEat helps students compare current menus before deciding where to eat near Universidad de los Andes.
This page consolidates the Sprint 3 deliverable: the Sprint 2 feature inventory, new business questions,
eventual connectivity, local storage, concurrency, caching, implementation evidence and delivery checklist.
[Sprint 1](../wiki/Sprint-1) contains the original questions and design; [Sprint 2](../wiki/Sprint-2) remains the historical record.

**Implementation snapshot: 30 October 2026.** iOS was checked against `main` at `fb8854e`, including Juan's
folder/name refactor, caches, BQ-04 summary, revised BQ-07 and dish-removal fix. Its simulator build, **12 core tests
and 71 application XCTest tests passed**. Backend `main` is `2c1ca98`, with passing CI. Physical-device
evidence, pilot outcomes and delivery actions are recorded separately; a passing test or a closed issue
does not establish completion of those actions.

| Component | Repository / navigation | Scope of this page |
|---|---|---|
| iOS | [SwiftUI app][ios-repo] · [main snapshot][ios-tree] · [CI][ios-ci] | Kevin David Alvarez Romero and Juan Esteban Rojas Castañeda; implementation verified against source and GitHub history |
| Shared backend | [Supabase service][back-repo] · [CI][back-ci] | Auth, one PostgreSQL database, `api-v1` and the existing analytics dashboard; access to private repository links requires its permissions |
| Android | [Kotlin app](https://github.com/cmolina12/UniEat-Android) | Contributions already published by Camilo, Samuel and Juan José remain in the Android subsections; optional image embeds were removed at Kevin's request, while their files were retained |
| Coordination | [Public iOS Kanban][kanban] · [iOS milestone][ios-milestone] · [backend milestone][back-milestone] | Issues, owners, review and integration history |

## Contents

1. [Plan, ownership and integration](#1-plan-ownership-and-integration)
2. [Feature inventory](#2-feature-inventory)
3. [Business questions and analytics](#3-business-questions)
4. [Architecture, threading and local storage](#4-architecture-threading-and-local-storage)
5. [Eventual connectivity by feature](#5-eventual-connectivity-by-feature)
6. [Caching policies](#6-caching-policies)
7. [Verification and evidence register](#7-verification-and-evidence-register)
8. [Individual explanation and delivery checklist](#8-individual-explanation-and-delivery-checklist)
9. [References and maintenance](#9-references-and-maintenance)

## 1. Plan, ownership and integration

**Deadline: 31 October 2026, 05:00 America/Bogota (10:00 UTC).** The written deliverable is this wiki in
the group repository. The repository link must be submitted through Bloque Neón; distribution, video and
real-device coordination have their own checklist in §8.

### iOS: ownership and current status

| Owner | Sprint 3 implementation | Evidence / remaining work |
|---|---|---|
| Kevin | BQ-08; concurrent feed-image loading and local-content actor; relational saved menus/feed; image files and preferences; NSCache feed, offline-filter LRU and Kingfisher; Today, Filters, Saved and Pick for me offline; cross-screen recovery corrections | Implementation [#30][i30], [#32][i32], [#34][i34], [#36][i36], [#38][i38], [#54-#58][i54] and [#62][i62] integrated/closed. Physical-device walkthrough and delivery remain in [#44][i44]; image uploads are optional. |
| Juan Esteban | Detail/account concurrency; SwiftData report outbox; detail/draft files; BQ-04 clarity; detail LRU and panel NSCache; detail/report/publish/performance offline | Implementation [#29][i29], [#31][i31], [#33][i33], [#35][i35] and [#37][i37] closed. Revised BQ-07 implemented in [#75][pr75] / [backend #18][back-pr18], with [#43][i43] / [backend #15][back-i15] closed; definition alignment below remains to document. Cross-review [#59][i59] and Instruments [#60][i60] remain open. |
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
| [#75][pr75], [#77][pr77] | Juan's usual-wait fallback and simpler question cards, then stable dish-ID bindings so removing a dish does not crash the publishing form. BQ-08's recent-evidence rule remains unchanged. |

The [public Kanban][kanban] preserves Sprint 2 history and filters Sprint 3 by milestones. Kevin is project
admin and Juan has Write access. Flow: **Backlog → Ready → In progress → In review → Done**. Frontend changes
use PR review; the old #52 → #53 → #61 dependency chain is completed. Backend work follows the team's
direct commit/push agreement; existing PRs remain historical evidence, and no backend PR is currently open.
No messages to teaching assistants or submissions are inferred from this documentation update.

### Android: plan and ownership

[Android repository](https://github.com/cmolina12/UniEat-Android) ·
[Sprint 3 milestone](https://github.com/cmolina12/UniEat-Android/milestone/2) ·
[Sprint 3 Kanban](https://github.com/users/cmolina12/projects/3). Each feature is developed on its own branch
and integrated through a pull request; issues carry the owner's name in the title and are assigned to that owner.

| Owner | Android issues |
|---|---|
| Camilo | BQ-10 [#41](https://github.com/cmolina12/UniEat-Android/issues/41) [#42](https://github.com/cmolina12/UniEat-Android/issues/42) [#43](https://github.com/cmolina12/UniEat-Android/issues/43) [#44](https://github.com/cmolina12/UniEat-Android/issues/44) (A/B variant [#38](https://github.com/cmolina12/UniEat-Android/issues/38)–[#40](https://github.com/cmolina12/UniEat-Android/issues/40) dropped, see §3), local storage [#47](https://github.com/cmolina12/UniEat-Android/issues/47), multithreading [#48](https://github.com/cmolina12/UniEat-Android/issues/48), caching [#49](https://github.com/cmolina12/UniEat-Android/issues/49), eventual connectivity in his views [#75](https://github.com/cmolina12/UniEat-Android/issues/75). All closed. |
| Samuel | BQ-13 pilot, upload and backend [#89](https://github.com/cmolina12/UniEat-Android/issues/89), [#90](https://github.com/cmolina12/UniEat-Android/issues/90), [#91](https://github.com/cmolina12/UniEat-Android/issues/91); storage/concurrency/cache/connectivity [#92](https://github.com/cmolina12/UniEat-Android/issues/92)–[#95](https://github.com/cmolina12/UniEat-Android/issues/95). Open at this check; each author must add actual implementation/validation. |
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

### iOS: features carried from Sprint 2 and Sprint 3 changes

| Feature / user | Delivered behavior and Sprint 3 change | Implementation |
|---|---|---|
| Sign-in / registration | Supabase Auth, validation and Keychain credentials; preserves fields on connectivity failure; no new-account offline sign-in | [AuthViewModel][src-auth], [SessionStore][src-session] |
| Profile and effective roles | Server `/me` remains authoritative; dated account snapshot restores navigation by UUID offline; remote verification required for privileged changes | [SessionStore][src-session], [Profile][src-profile] |
| Today / BQ-03 | Current server-ranked menus, validity and matching explanations; stable row identity, compatible copy during refresh and dated offline recovery | [FeedView][src-feed-view], [FeedViewModel][src-feed] |
| Budget, diet, time, area and payment filters | API online; compatible local catalog offline; budget/diet constraints must match the same dish and unknown data is explicit | [FiltersViewModel][src-filters], [OfflineMenuFiltering][src-filter-rules] |
| Pick for me | Uses the applied feed and filters, including offline options; preserves the server's order rather than inventing a second ranking | [RecommendationViewModel][src-recommend] |
| Saved menus | Account-scoped SwiftData menu/dish relationships, original save date, local removal and recovery after relaunch | [SavedMenusViewModel][src-saved], [local models][src-local-models] |
| Menu detail / BQ-04 | Validity, current version, changes and pending reports; memory/file fallback and current server response; known expired/closed menus restrict actions | [MenuDetailViewModel][src-detail], [MenuDetailService][src-detail-service] |
| Queue indicator / insufficient information | Recent estimate or labeled historical fallback in detail; missing evidence is not zero. Feed ranking and BQ-08 retain the recent-only rule | [WaitTimeCard][src-wait-card], [WaitIndicatorPilot][src-pilot] |
| Selection and self-reported arrival | Distinct user actions recorded against publication/version; arrival requires a selection; neither action verifies a purchase | [MenuDetailViewModel][src-detail], [EventService][src-events] |
| Community reports | Persist before sending; stable retry ID, observed time, original version and explicit rejection state; student reports do not silently overwrite official publications | [ReportFacade][src-reports], [LocalDatabase][src-database] |
| Publish / edit / close | Restaurant permissions, approved establishment and optimistic `expectedVersion`; durable new-publication draft, late-read protection and feed/catalog invalidation after mutation | [PublishViewModel][src-publish], [PublishService][src-publish-service] |
| Establishment requests | Form and selected pin retained in the view; GPS/geocoding have distinct connectivity needs; sending requires a server response | [EstablishmentViewModel][src-establishment] |
| Admin roles / approvals | Existing server-authorized workflows; downloaded lists remain readable; actions require connection and verified account | [AdminRolesViewModel][src-roles], [AdminApprovalsViewModel][src-approvals] |
| Admin dashboard / restaurant metrics | Shared database-backed analytics; separate 7/28-day cached periods, role scope, dates and explicit empty/unavailable states; BQ-04 summary and BQ-08 section | [PerformanceView][src-performance-view], [PerformanceViewModel][src-performance] |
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

Feed, filters, recommendation and BQ-06 (Juan José) and login, session, profile and BQ-01 (Samuel) are carried from
Sprint 2; their Sprint 3 changes are tracked in their issues in §1.

## 3. Business questions

### iOS: question, author, type and rationale

The identifiers and original questions come from [Sprint 1 §6](../wiki/Sprint-1#6-business-questions).
Each student's new question is distinct from their Sprint 2 question.

| BQ | Author / type | Answer, relevance and status |
|---|---|---|
| BQ-03: Relevant Menus for the Current Student | Kevin / Type 2 / Sprint 2 | Ranked valid menus for budget, diet, area and available time. Retained in the feed; automatic catalog warm-up is excluded from user-search counts. |
| BQ-04: Publication Validity and Reported Changes | Juan / Type 2 / Sprint 2 | Validity/version/report notices before a student travels. Continued in Sprint 3 through clearer dashboard percentages, distinct menu counts and a concise iOS summary; not counted as the new BQ. |
| **BQ-08: Waiting-Time Indicator Evaluation** | **Kevin / Type 3 / Sprint 3** | Does displaying a wait indicator reduce selections followed within ten minutes by a long-line complaint or another-establishment selection, compared with no indicator? Evaluates whether to keep/redesign the feature; connects to PAS-06 and students' limited breaks. **Implemented in app, API, SQL and shared dashboard; real pilot outcomes not established here.** |
| **BQ-07: Waiting time for the selected establishment (revised)** | **Juan / Type 2 / Sprint 3 implementation** | Current detail shows a recent estimate or a labeled usual wait for that establishment, weekday and time; the shared dashboard shows its basis per establishment. Implemented in [iOS #75][pr75] / [backend #18][back-pr18]; original positive-confirmation proposal discarded. **Document the replacement rationale and alignment with the Sprint 1 identifiers/category limits.** |

The BQ-07 implementation now differs from the original Sprint 1 positive-confirmation question. It closely
matches Sprint 1's BQ-06 wait-estimation topic: the team should explicitly record the replacement rationale,
identifier mapping and consistency with the course's question-type limits. Do not present the discarded
confirmation experiment as implemented. The new historical fallback uses the same establishment, weekday
and ±30-minute time slot over four weeks, one observation per student/day and at least three observations.
`waitMinutes` remains recent-only for ranking and BQ-08; historical-only evidence does not make a pilot
exposure eligible.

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

### BQ-08: how to test the app-to-dashboard flow

**Open the UniEat dashboard.** From the updated backend checkout, run:

```sh
python -m http.server 8765 --bind 127.0.0.1 --directory dashboard
```

On macOS use `python3` instead of `python`. Open `http://127.0.0.1:8765/` and sign in with a **UniEat
admin email/password**. The project URL/publishable key must match the iOS app. A GitHub/Supabase console
session is separate from this app account. Stop the local server with Ctrl+C when finished; opening the
HTML directly is also supported. The HTML table gives the detailed counters; the simplified iOS
Rendimiento card shows the resulting answer and completed group sizes.

Select **Last 7 days** (or 28 for older observations), then find **“BQ-08 · Does displaying the wait indicator
help?”**. It refreshes every three seconds while visible. This dashboard reads the data; opening it does
not enroll a student or generate a selection.

1. **Prepare an eligible menu.** Use an active publication whose recent queue estimate has at least three
   observations from different students in the last 30 minutes. Prepare these before enrolling the pilot
   accounts, or use separate supporting accounts, so an earlier selection does not consume a participant's
   first eligible attempt. In iOS: open the menu, choose it, mark
   self-reported arrival and use “¿Cuánta fila hay?” → “Enviar tiempo de fila”. For a genuine pilot use actual
   observations; controlled synthetic data belongs in a local/test environment. The new historical
   “Normalmente…” estimate alone does **not** satisfy BQ-08's recent-evidence rule.
2. **Enroll from the student app.** Sign in as a student, go to Perfil and enable **“Participar en la evaluación
   del indicador de fila”**. Admin/restaurant accounts cannot enroll. Keep the app connected and return to Hoy;
   refresh after the queue evidence is available. The server randomly assigns control or treatment for that
   session. Control shows “Evaluación en curso”; treatment shows the supported `~N min de fila` indicator.
3. **Record the initial selection.** After viewing that live feed card, open it and tap **“Elegir este menú”**.
   Opening a detail alone is not a selection. Keep the same student account for follow-up. The menu/version
   must match its recorded exposure; offline copies do not create eligible initial observations.
4. **Exercise follow-up.** Within ten minutes, either choose a menu from a **different establishment**, or
   use “Reportar un cambio” → **“La fila fue demasiado larga”**. For a no-outcome case do neither. Sending a
   numeric number of wait minutes is an observation, not that complaint. Both outcomes together count once.
5. **Observe completion.** Refresh the dashboard while waiting. A selection remains “Windows in progress”
   until its full ten-minute window has elapsed, even if a complaint arrived earlier. Afterwards it moves
   to “Complete selections”; the combined outcome appears for that completed follow-up when applicable.
6. **Interpret the comparison.** A numeric rate requires five completed eligible selections in that variant;
   the difference needs both variants to meet that minimum. Assignment is random, so ten sessions do not
   guarantee five per group. Each assigned session contributes one initial selection. Repeated clicks in
   one session do not fill the sample, and repeated users must not be presented as independent participants.

| Dashboard row | Expected transition / diagnostic |
|---|---|
| Assigned sessions | Increases after successful opt-in/assignment; zero means there is no enrolled assignment in the selected period |
| Exposed sessions | Increases after an eligible live feed impression; assigned but zero exposed suggests missing recent queue evidence, offline/cached source or unsent events |
| Windows in progress | Increases after the first eligible selection until ten minutes have elapsed |
| Complete selections | Increases when that observation window is complete; it is the rate denominator |
| Combined outcomes (counted once) | Increases for a completed follow-up with complaint or another-establishment selection |
| Combined outcome rate / result | `—` / “Insufficient data” is correct below the minimum; a negative with-minus-without difference is an observed lower outcome rate with the indicator, not causal proof |

**Read-only diagnostic, 30 October 2026:** the shared seven-day aggregate had **0 assignments in both
variants**, and the database had **8 active menus, 0 with sufficient recent queue evidence**. Thus a missing
comparison was expected: no eligible cohort had started. Deployment inspection found `api-v1` **v13 ACTIVE**
and all **14 migrations aligned**. No pilot events or assignments were inserted during this check.

For the project owner, `select public.bq08_snapshot(7);` in Supabase SQL Editor inspects the same aggregate
used by the endpoint. It diagnoses the pipeline; it does not create a participant or replace the dashboard.
If a student's assignment succeeds but the exposure does not increase, first check the recent-evidence rule
and a live refresh. If exposure exists but no initial selection appears, check the actual “Elegir este menú”
action, matching publication/version and event upload.

**Automated calculation check (local stack).** In a disposable local Supabase environment with Docker running:

```sh
npm ci
npm run start
npm run db:reset
npx supabase test db --local supabase/tests/database/bq08.test.sql
```

`db:reset` recreates that local test database. The BQ-08 file has **14 pgTAP assertions**, uses synthetic
fixtures inside a transaction and ends with rollback. It covers complete/incomplete windows, no double
counting, numeric/late complaints, offline exclusion and sample suppression. Consequently it does **not**
leave demo figures in the dashboard after it finishes. The integration suite additionally tests assignment,
consent, roles and event metadata. These tests passed in [backend CI][back-ci]; this workstation's Docker
daemon was stopped, so a new local SQL execution was not claimed. The app/pilot walkthrough remains the
way to demonstrate real data flowing through the system.

### Android business questions

| BQ | Author / type | Rationale and status |
|---|---|---|
| **BQ-10: Entrance Information Presentation** | Camilo / **Type 3** (feature analysis), [Sprint 1 §6.3](../wiki/Sprint-1#bq-10--entrance-information-presentation) | Do establishments with complete location references (pin, photo and entrance description) get more reported arrivals and fewer "couldn't find it" reports than establishments missing at least one? It evaluates whether the location card (BQ-05, Sprint 2) actually helps students reach the place. **Implemented end to end.** |
| **BQ-13: Connectivity and Cache Evaluation** | Samuel / Type 5 (Type*, combining Types 1 and 3), [Sprint 1](../wiki/Sprint-1#bq-13--connectivity-and-cache-evaluation) | Compare feed-rendering time and sessions without selection between cache-enabled and online-only variants under comparable connections; supports the cache decision. Current tracking: [#89](https://github.com/cmolina12/UniEat-Android/issues/89)–[#95](https://github.com/cmolina12/UniEat-Android/issues/95), open; implementation/results still to be documented by Samuel. |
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
| Samuel, Juan José | Their strategies are tracked in their issues ([#83](https://github.com/cmolina12/UniEat-Android/issues/83) for Juan José) | |

| Storage (Camilo) | Data and scope | Rationale |
|---|---|---|
| **Relational, Room** | [PendingReport.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/PendingReport.kt): `pending_reports` table with the report, its menu version and the time it was observed | A report made in a basement is not lost; it is sent later with the version the student actually saw. Rows survive a process restart ([#69](https://github.com/cmolina12/UniEat-Android/pull/69)) |
| **Preferences, DataStore** (`unieat_settings`) | [PerformancePreferences.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/PerformancePreferences.kt): Rendimiento period (7/28). [ProfileCache.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/ProfileCache.kt): last `GET /me` for the signed-in user id | Small key-value settings. The saved profile keeps the role, the tabs and the role sections when the app is opened offline ([#70](https://github.com/cmolina12/UniEat-Android/pull/70), [#71](https://github.com/cmolina12/UniEat-Android/pull/71)) |
| **Files, app-private JSON** | `PerformanceSnapshots`: last dashboard per role and period. [OfflineStore.kt](https://github.com/cmolina12/UniEat-Android/blob/main/app/src/main/java/co/edu/uniandes/unieat/data/local/OfflineStore.kt): last lists and drafts of Publicar, Mis establecimientos and Admin | Larger structured results. Each file is written to a temporary file and moved over the old one (atomic), so a crash never leaves a damaged copy ([#70](https://github.com/cmolina12/UniEat-Android/pull/70), [#72](https://github.com/cmolina12/UniEat-Android/pull/72)) |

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

The feed, filter and recommendation views of Juan José and the login/profile views of Samuel keep the Sprint 2
behavior listed above; their Sprint 3 connectivity work is tracked in [#85](https://github.com/cmolina12/UniEat-Android/issues/85) and [#46](https://github.com/cmolina12/UniEat-Android/issues/46).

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

The disk copies of §4 (feed, Rendimiento, lists) survive a process restart; the in-memory caches above only make
the current session faster and are never presented as live data.

## 7. Verification and evidence register

### iOS and shared backend: verified checks

| Scope / revision | Actual evidence | Meaning / limits |
|---|---|---|
| iOS `main` `fb8854e` | [CI run 41155343708][ios-ci]: simulator build, **12 core tests + 71 app XCTest, zero failures** | Includes four new detail/panel cache tests, 17 offline-screen regressions, three offline-filter LRU tests and earlier storage/session/feed/image/report tests. Simulator evidence, not a physical iPhone run. |
| Backend `main` `2c1ca98` | [CI run 41152829321][back-ci]: **37 domain tests, 6 dashboard tests, 28 API tests, 41 pgTAP assertions**, all passed | Latest BQ-04/BQ-07 additions included; synthetic SQL fixtures are transaction-rolled-back test data, not pilot participants. |
| Shared environment, read-only check 30 October | `api-v1` **v13 ACTIVE**, all **14 local/remote migration entries aligned**, including BQ-04 and historical wait | This verifies deployment metadata/history and BQ-08's database aggregate. The [earlier v12 deployment record][back-deployment] remains historical; this check does not claim a new authenticated HTTP walkthrough. |
| Earlier integration evidence | [#52 CI](https://github.com/k-alvarezr/UniEat---iOS/actions/runs/41030639676), [#53 CI](https://github.com/k-alvarezr/UniEat---iOS/actions/runs/41053353103), [#61 CI](https://github.com/k-alvarezr/UniEat---iOS/actions/runs/41096035267) | Historical regression records and authorship. Current source/CI above supersede old policy/name descriptions. |

The recorded deployment verified Auth, JWT/role enforcement, automatic feed/detail, consent/platform checks,
RLS/private RPC grants and retry timestamps; diagnostic identity/test assignments were removed or rolled back.
Existing data and demo cron jobs were preserved. The record had no real pilot assignments; it does not claim
current participant counts or an efficacy result. The implemented analytics use the shared database/pipeline
and existing panel; the pending BQs listed in §3 are not implied to be complete.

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
| Offline scenarios and behavior | Camilo | Documented in §5; original optional images retained in the wiki files/history |
| APK through Firebase to the 7 TAs and Teams message | Team | [#57](https://github.com/cmolina12/UniEat-Android/issues/57), pending |
| Samuel's and Juan José's BQs and strategies | Each author | Samuel [#89](https://github.com/cmolina12/UniEat-Android/issues/89)–[#95](https://github.com/cmolina12/UniEat-Android/issues/95); Juan José [#79](https://github.com/cmolina12/UniEat-Android/issues/79)–[#86](https://github.com/cmolina12/UniEat-Android/issues/86) |
| Bloque Neón submission | Team | [#58](https://github.com/cmolina12/UniEat-Android/issues/58), pending |

## 8. Individual explanation and delivery checklist

### Requirement-to-section map

| Deliverable / viva voce requirement | Where it is consolidated | Remaining acceptance |
|---|---|---|
| All Sprint 2 and Sprint 3 features and feedback corrections | §1-§2 | Verify on device with the submitted commit |
| New BQ per student, author/type/rationale, original Sprint 1 question | §3 | Document revised Juan BQ-07's Sprint 1 mapping/type rationale and each Android author's own completion; real results if claimed |
| DB-connected analytics and GUI in the same dashboard/pipeline | §3, §7 | Actual app/panel demonstration; no manual data files replacing the pipeline |
| Concurrency per author: scope, I/O/Main separation, results/cancellation | §4 | Each student explains their own and their partner's implementation |
| Local relational storage, files and preferences/Keychain | §4 | Show persistence/relaunch and ownership; explain recoverable cache versus user/pending data |
| Eventual connectivity for each feature, useful offline navigation/actions | §5 and demonstration guidance §7 | Show the documented behavior and useful offline features; screenshots are optional |
| Image library and cache structure/parameters/decisions | §6 | Explain eviction/TTL/keys/costs; physical measurements where claimed |
| Collaboration: issues, milestones, Kanban, commits and PR review | §1 links and repository history | Preserve authentic authorship/reviews and update actual task criteria |
| Real devices, video, distribution and submission | Checklist below | Human actions and accessible links still required |

The viva voce rubric evaluates BQ (10), concurrency (20), storage (20), connectivity (20), caching (20)
and explanation of the same-platform partner's strategies (20). Start by justifying the four technical
strategy groups, about one minute each, then demonstrate code/actions and answer questions. Listed code
and parameters support preparation; they do not certify individual understanding or guarantee points.

### Remaining Android author spaces

The Android subsections contain their subgroup's published text; optional screenshot embeds were removed without deleting their files. This text comes from wiki
revisions `e975dd2`/`84d7381`/`13c06c7`, not independently re-audited as iOS work. Extend those sections with each
remaining author's real implementation/evidence. The slots below reserve that work without overwriting Camilo.

| Author | New BQ and analytics slot | Concurrency / storage / caching slot | Per-view connectivity and device evidence slot |
|---|---|---|---|
| Samuel Rozen | **TO COMPLETE:** BQ-13 app → database → shared panel and actual code/PR; [#89](https://github.com/cmolina12/UniEat-Android/issues/89)–[#91](https://github.com/cmolina12/UniEat-Android/issues/91) | **TO COMPLETE:** storage [#92](https://github.com/cmolina12/UniEat-Android/issues/92), concurrency [#93](https://github.com/cmolina12/UniEat-Android/issues/93), cache [#94](https://github.com/cmolina12/UniEat-Android/issues/94), with source/decisions | **TO COMPLETE:** own-screen connectivity [#95](https://github.com/cmolina12/UniEat-Android/issues/95), device/OS/commit and observed behavior; optional supporting media |
| Juan José Murillo | **TO COMPLETE:** BQ-11 question/type/rationale, aggregation and shared panel; [Android #51](https://github.com/cmolina12/UniEat-Android/issues/51), [#79](https://github.com/cmolina12/UniEat-Android/issues/79), [#80](https://github.com/cmolina12/UniEat-Android/issues/80) | **TO COMPLETE:** individual evidence for [#82](https://github.com/cmolina12/UniEat-Android/issues/82), [#83](https://github.com/cmolina12/UniEat-Android/issues/83), [#84](https://github.com/cmolina12/UniEat-Android/issues/84) | **TO COMPLETE:** [#85](https://github.com/cmolina12/UniEat-Android/issues/85), [#86](https://github.com/cmolina12/UniEat-Android/issues/86), own-screen/device demonstration |
| Camilo Molina | Published BQ-10 comparison/design decision in §3 | Published Kotlin/Room/DataStore/files/Coil/LruCache/SparseArray decisions in §4/§6 | Published emulator scenarios in §5; physical-device/distribution follow-up remains in §7 |

### Final delivery actions and links

- [x] Consolidated Sprint 3 wiki page with iOS ownership, code, decisions, current CI and preserved Android sections.
- [x] iOS implementation/optimization PRs through #77 integrated into `main`; 12 core + 71 app tests and build passed at the recorded revision.
- [ ] Align the revised BQ-07 definition with Sprint 1 identifiers/type limits and document its replacement rationale; complete remaining individual Android material.
- [ ] Complete the real-device demonstration for each platform using the scenarios in §5; screenshots are optional, with no mandatory upload slots.
- [ ] Complete the team's cross-review/QA follow-ups in #59/#60 and document corrections; no separate Instruments upload requirement is claimed.
- [ ] Record and link the **six-minute ethics video**: **PENDING LINK**. Add authors, duration and access verification. Discuss consent, user-linked events, retention/account isolation, estimation uncertainty, participant withdrawal and responsible interpretation; align the final video with the course competences sheet.
- [ ] Rehearse each author's own four strategy groups and explanation of the same-platform partner's code.
- [ ] iOS: team sends the required Teams notice/coordinates the TA's physical-device test: **PENDING RECORD**.
- [ ] Android: team sends Firebase invitations/APK to the assigned TAs and the required Teams notice: **PENDING RECORD**; see the Android issues in §7 and the activity's recipient list.
- [ ] Team submits the **group repository link in Bloque Neón before the deadline** and records confirmation: **PENDING RECORD**.
- [ ] Verify public wiki/project access, repository/source permissions, video link permissions and legibility of any optional visual material before submission.

The activity provides a ten-minute grace period for the distribution/coordination messages after the deadline;
this is not an extension of the wiki/repository submission deadline. GitHub edit timestamps are part of the
course's submission verification. No Teams message, invitation, video, pilot result or submission is claimed
as completed by writing this page.

## 9. References and maintenance

- Course references supplied to the team: **ISIS3510-SPRINT3-Activity description**, pp. 1–6, and **VivaVoce3**.
  They define the inventory/justifications, individual implementation/explanation, real-device demonstration,
  collaboration, ethics video and submission requirements mapped in §8.
- [Sprint 1 definitions and original BQs](../wiki/Sprint-1#6-business-questions), [Sprint 2 implementation](../wiki/Sprint-2).
- [Current iOS architecture][ios-architecture], [iOS source snapshot][ios-tree], [shared BQ-08 contract][back-bq08],
  [recorded deployment][back-deployment], and CI/review links above.

Update the corresponding platform/author section with each merged change and actual evidence. Keep the
recorded commit and test link together. Replace pending slots only when the artifact/action exists; an issue
closed for implementation is not a substitute for a pending device/video/delivery record.

[ios-repo]: https://github.com/k-alvarezr/UniEat---iOS
[ios-tree]: https://github.com/k-alvarezr/UniEat---iOS/tree/fb8854e06206a1e70413e26b56c0b52f9b2ac99d
[ios-ci]: https://github.com/k-alvarezr/UniEat---iOS/actions/runs/41155343708
[back-repo]: https://github.com/EstebanRojas01/UniEat---iOS-Back
[back-ci]: https://github.com/EstebanRojas01/UniEat---iOS-Back/actions/runs/41152829321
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
