# Sprint 4: TODO title

> TODO (team): short introduction, written by the team.

**Implementation snapshot: TODO date.** TODO: iOS `main` commit, backend `main` commit, test results on a physical device.

| Component | Repository / navigation | Scope of this page |
|---|---|---|
| iOS | [SwiftUI app][ios-repo] · [CI][ios-ci] | TODO |
| Shared backend | [Supabase service][back-repo] · [CI][back-ci] | TODO |
| Android | [Kotlin app](https://github.com/cmolina12/UniEat-Android) | TODO |
| Coordination | [Public iOS Kanban][kanban] · [iOS Sprint 4 milestone][ios-milestone] | TODO |

### At a glance: Sprint 4 by author

| Author | New feature | New view | New BQ | Concurrency | Local storage | Caching | Connectivity |
|---|---|---|---|---|---|---|---|
| Juan Esteban | TODO (§2, §4) | TODO (§4) | **BQ-16** · Type 3 (§5) | TODO (§6) | TODO (§7) | TODO (§8) | TODO (§9) |
| Kevin | TODO | TODO | TODO | TODO | TODO | TODO | TODO |
| Camilo | TODO | TODO | TODO | TODO | TODO | TODO | TODO |
| Samuel | TODO | TODO | TODO | TODO | TODO | TODO | TODO |
| Juan José | TODO | TODO | TODO | TODO | TODO | TODO | TODO |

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

| Owner | Sprint 4 implementation | Evidence / remaining work |
|---|---|---|
| Juan Esteban | TODO | Issues [#83][i83], [#84][i84], [#85][i85], [#86][i86], [#87][i87], [#88][i88], [#89][i89], [#90][i90] · PRs [#91][pr91], [#92][pr92], TODO |
| Kevin | TODO | TODO |
| Both | TODO | TODO |

### iOS: integrated changes and feedback corrections

| Integrated PRs | Result and reason |
|---|---|
| [#91][pr91] | TODO |
| [#92][pr92] | TODO |
| TODO | TODO |

### iOS: changes after the Sprint 3 oral exam feedback

| Feedback received | Change made | Evidence |
|---|---|---|
| TODO | TODO | TODO |

### Android: plan and ownership

> TODO (Camilo, Samuel, Juan José).

#### Android: changes after the Sprint 3 oral exam feedback

| Feedback received | Change made | Evidence |
|---|---|---|
| TODO | TODO | TODO |

## 2. Value proposition: initial vs delivered

> TODO (team, 10 pts): argue that the value proposition is delivered, based on implemented features, business questions, revenue model and collected data; compare the initial proposition with the final app.

### Initial value proposition

TODO

### What the final app delivers

| Value proposition element | Implemented features | Business questions | Collected data |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

### Revenue model and data

TODO

### Differences from the initial proposition

TODO

## 3. Feature inventory by sprint

### iOS

| Feature | Sprint | Owner | Notes |
|---|---|---|---|
| TODO (carry Sprint 2 rows) | Sprint 2 | TODO | TODO |
| TODO (carry Sprint 3 rows) | Sprint 3 | TODO | TODO |
| TODO | Sprint 4 | Juan Esteban | TODO |
| TODO | Sprint 4 | Kevin | TODO |

### Android

| Feature | Sprint | Owner | Notes |
|---|---|---|---|
| TODO | Sprint 2 | TODO | TODO |
| TODO | Sprint 3 | TODO | TODO |
| TODO | Sprint 4 | TODO | TODO |

## 4. New views and features per teammate

| Teammate | New view (15 pts) | New feature (80 pts) | Strategies inside the feature |
|---|---|---|---|
| Juan Esteban | TODO | TODO | TODO |
| Kevin | TODO | TODO | TODO |
| Camilo | TODO | TODO | TODO |
| Samuel | TODO | TODO | TODO |
| Juan José | TODO | TODO | TODO |

### Juan Esteban: TODO feature name

TODO

### Kevin: TODO

> TODO (Kevin).

### Mirror apps: same features and views on iOS and Android

The apps are mirror apps: each Sprint 4 feature and view must exist on both platforms. The iOS subgroup has two students and the Android subgroup three, so TODO (team): explain how the five new features and views are mirrored.

| Feature / view | iOS (owner) | Android (owner) | Status |
|---|---|---|---|
| Mis reportes (list and restaurant detail) | Juan Esteban | TODO | TODO |
| TODO (Kevin's feature) | Kevin | TODO | TODO |
| TODO (Android features) | TODO | TODO | TODO |

## 5. Business questions

The identifiers come from [Sprint 1 §6](../wiki/Sprint-1#6-business-questions). Each student's Sprint 4 question is different from their Sprint 2 and Sprint 3 questions.

### iOS: question, author, type and rationale

| BQ | Author / type | Answer, relevance and status |
|---|---|---|
| BQ-04 | Juan / Type 2 / Sprint 2 | TODO |
| BQ-12 | Juan / Type 4 / Sprint 3 | TODO |
| **BQ-16** | **Juan / Type 3 / Sprint 4** | TODO |
| TODO | Kevin / TODO / Sprint 4 | TODO |

### BQ-16 pipeline and definitions

TODO: question · why Type 3 · relation to BQ-07 · data · pipeline (diagram) · dashboard section · evidence (screenshot).

### TODO (Kevin's Sprint 4 BQ)

> TODO (Kevin).

### Android: question, author, type and rationale

| BQ | Author / type | Answer, relevance and status |
|---|---|---|
| TODO | TODO / TODO / Sprint 4 | TODO |

> TODO (Camilo, Samuel, Juan José): pipeline and definitions of each Sprint 4 BQ.

## 6. Multithreading strategies

> Per app, at least one new feature must implement multithreading, at least one local storage and every functionality eventual connectivity.

### iOS: Juan Esteban

| Where | Strategy | Scope (which thread) | Why |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

### iOS: Kevin

> TODO (Kevin).

### Android

> TODO (Camilo, Samuel, Juan José).

## 7. Local storage strategies

### iOS: Juan Esteban

| Data | Store | Lifetime / isolation | Why |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

### iOS: Kevin

> TODO (Kevin).

### Android

> TODO (Camilo, Samuel, Juan José).

## 8. Caching strategies

> Per app, at least one new feature must implement caching; this is optional for subgroups of two students (iOS).

### iOS: Juan Esteban

| Cache | Structure and parameters | Decision | Measurement |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

### iOS: Kevin

> TODO (Kevin).

### Android

> TODO (Camilo, Samuel, Juan José).

## 9. Eventual connectivity by feature

### iOS: Juan Esteban

| View | Online | Offline | Recovery |
|---|---|---|---|
| TODO | TODO | TODO | TODO |

### iOS: Kevin

> TODO (Kevin).

### Android

> TODO (Camilo, Samuel, Juan José).

## 10. Micro-optimizations measured with profiling

> TODO (team, 40 pts): one per teammate, each with profiling evidence before and after, and the code that supports it.

### iOS: Juan Esteban

| | Description |
|---|---|
| Problem | TODO |
| Profiling tool and scenario | TODO |
| Before | TODO (Instruments screenshot / numbers) |
| Change | TODO (code) |
| After | TODO (Instruments screenshot / numbers) |
| Conclusion | TODO |

### iOS: Kevin

> TODO (Kevin).

### Android

> TODO (Camilo, Samuel, Juan José).

## 11. Verification and evidence register

| Check | Result | Evidence |
|---|---|---|
| TODO | TODO | TODO |

## 12. Collaboration and repository practices

> TODO (team): evidence for the co-evaluation multipliers (repository management and collaboration practices).

| Practice | iOS / shared backend | Android |
|---|---|---|
| Milestone and issues | [iOS Sprint 4 milestone][ios-milestone] · TODO | TODO |
| Kanban board | [Public iOS Kanban][kanban] | TODO |
| Pull requests, review and squash merge | TODO | TODO |
| Commits by each teammate | TODO | TODO |

## 13. Ethics video

TODO (link)

[ios-repo]: https://github.com/k-alvarezr/UniEat---iOS
[ios-ci]: https://github.com/k-alvarezr/UniEat---iOS/actions
[back-repo]: https://github.com/EstebanRojas01/UniEat---iOS-Back
[back-ci]: https://github.com/EstebanRojas01/UniEat---iOS-Back/actions
[kanban]: https://github.com/users/k-alvarezr/projects/2/views/6
[ios-milestone]: https://github.com/k-alvarezr/UniEat---iOS/milestones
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
