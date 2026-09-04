# Sprint 1 — Solution Context and Design

**Project:** UniEat — Daily Menu Feed
**Course:** ISIS-3510 — Construcción de Aplicaciones Móviles
**Team members:** [Nombres de los cinco integrantes]

## Table of Contents

1. [Problem, Solution and Business Model](#1-problem-solution-and-business-model)
2. [Problems, Alternatives and Solutions](#2-problems-alternatives-and-solutions)
3. [Context Canvas](#3-context-canvas)
4. [Personas](#4-personas)
5. [Empathy Maps](#5-empathy-maps)
6. [Business Questions](#6-business-questions)
7. [Value-Driven Map](#7-value-driven-map)
8. [Functional Scenarios](#8-functional-scenarios)
9. [Quality Scenarios](#9-quality-scenarios)
10. [Ethics Video](#10-ethics-video)
11. [Collaboration and Project Management](#11-collaboration-and-project-management)
12. [Supporting Evidence and References](#12-supporting-evidence-and-references)

---

## 1. Problem, Solution and Business Model

### 1.1 Selected Problem and Context

The selected problem is the difficulty university students face when discovering, comparing, and locating food options on and around the Universidad de los Andes campus. The interviews identified information gaps concerning current menus, prices, dietary options, location, and waiting times.

These gaps become particularly relevant when students need to eat between classes. Their decision must account for their budget, the time available, and the distance to their next activity. Finding missing information by walking between establishments consumes part of the same break they need for eating.

The project focuses on access to current food information at the moment of deciding. This focus led to the selection of **UniEat — Daily Menu Feed**, through which establishments would publish their daily offers and students would compare them before travelling.

The research supporting this problem consists of three food-related interviews. Their findings inform the proposed design; they do not establish how frequently these difficulties occur across the entire student population.

### 1.2 Research Findings Supporting the Problem

| Evidence and attribution | Relevant findings | Design implication |
|---|---|---|
| **Interview 1 — Cristal**, conducted by **Juan Esteban Rojas Castañeda**. [MS2 situations](https://github.com/EstebanRojas01/Moviles/wiki/MS2#situations--interview-1). | Cristal discovers establishments through classmates, considers food type, price, and distance, and returns to familiar places when she does not know the alternatives. | Make nearby alternatives visible and provide comparable information before the student decides where to go. |
| **Interview 3 — Allison**, conducted by **Kevin Alvarez**. [MS2 situations](https://github.com/EstebanRojas01/Moviles/wiki/MS2#situations--interview-3). | Allison considers price, location, quality, and service speed. She consults friends and online sources, and described difficulty finding a recommended establishment with an unclear facade or entrance. | Combine relevant decision information with location references that help students recognize the establishment. |
| **Interview 6 — Santiago**, conducted by **Camilo Molina**. [MS3 interview notes](https://github.com/EstebanRojas01/Moviles/wiki/MS3#63-interview-notes). | Santiago abandoned an establishment because of its queue, struggled to find current menus and prices, and described a group spending twenty minutes comparing options compatible with their budgets and a vegetarian requirement. | Support comparison using current menu information, price and dietary filters, and an estimate of waiting conditions. |

Together, these accounts identify a gap between knowing that food establishments exist and having enough current information to choose a suitable option. Students use friends, online content, and physical exploration, but these sources did not consistently provide the information the participants needed at the time of their decisions.

### 1.3 Proposed Solution and Scope

**UniEat — Daily Menu Feed** is a proposed mobile application where food establishments on and around campus publish what they are offering that day.

Each menu publication would include dishes, prices or clearly identified approximate prices, publication time, a validity window, and a link to the establishment's profile. Students would browse current publications, compare alternatives, and review location information before travelling.

The organizing unit is a time-bounded menu publication. Automatic expiry would hide or flag publications after their validity window, while student reports would help identify changes occurring before expiry, such as unavailable dishes or outdated prices. These mechanisms aim to reduce outdated information; their effectiveness depends on timely publications and reliable updates.

The design serves two main groups:

- **Students**, who consult and compare food options and can report discrepancies after visiting.
- **Establishment owners or managers**, who publish their offers, maintain their profiles, and review publication performance.

The daily menu feed was selected in the [MS3 decision process](https://github.com/EstebanRojas01/Moviles/wiki/MS3#25-selected-problem-and-idea). The [MS4 PAS hypotheses](https://github.com/EstebanRojas01/Moviles/wiki/MS4#3-problems-alternative-solution-pas-hypotheses-2-pts) subsequently refined the proposal with waiting-time information, publication analytics, and other supporting capabilities.

### 1.4 Main Features and Their Connection to User Needs

The following capabilities describe the proposed design. Their impact remains to be evaluated.

| Capability | Proposed behavior | Supporting evidence or design source |
|---|---|---|
| **Daily menu feed** | Bring today's menu publications together so students can compare dishes and prices before travelling. | Interviews 1, 3, and 6; selected solution in MS3. |
| **Publication validity and corrections** | Display publication and expiry information, hide or flag expired offers, and allow students to report discrepancies or unavailable items. | MS3 smart components; MS4 PAS 1. |
| **Filters and relevance ordering** | Help students find publications matching their stated budget, dietary requirements, location, and available time. Structured menu fields support comparison. | Interview 6; MS4 PAS 5 and PAS 7. |
| **Location and establishment details** | Show the map location, storefront reference, and available profile information, including accepted payment methods. Clearly indicate missing profile details. | Interview 3; MS4 PAS 3 and PAS 10. |
| **Waiting-time indicator** | Provide an estimated wait using recent student reports and historical patterns. Indicate when the information was updated or when there is insufficient evidence for an estimate. | Interview 6; MS4 PAS 6. |
| **Access during connectivity interruptions** | Display the last successfully loaded feed with its retrieval time, while excluding publications that have already expired. | MS4 PAS 9; proposed contextual requirement. |
| **Publication performance view** | Show establishments the impressions, detail openings, and arrival confirmations associated with their publications. | MS4 PAS 4; proposed establishment-facing capability. |

The waiting-time indicator addresses the feedback about queues by helping students assess an option before walking there. It would communicate an estimate rather than guarantee an exact waiting time.

Publication status must also remain explicit: **“no current menu published”** describes missing information. An establishment's opening status requires separate supporting information.

### 1.5 Value Proposition

**For students**

UniEat aims to help students choose a food option that fits their budget, dietary requirements, location, and available time before they start travelling. Its expected value is less effort spent gathering information and fewer unnecessary trips to establishments that do not meet their needs.

For Alex and Diego, the prospective personas developed in MS3, this means having clearer information for decisions made during short breaks or while moving between buildings.

**For establishments**

UniEat would provide a channel for presenting current offers to students looking for food nearby. Publication performance information would help owners understand whether their posts attract attention and lead to reported arrivals.

These metrics represent engagement with the application. Any relationship with purchases or increased sales would require additional evidence.

**Differentiation from current alternatives**

The proposed distinction is the combination of campus relevance, time-bounded menu publications, comparable prices and dietary information, location references, and waiting-time estimates in one decision flow.

This responds to the fragmented information described by the interview participants. The expected benefits have not yet been measured through a deployed application.

### 1.6 Business and Revenue Model

**Status: proposed business-model hypothesis, pending validation.**

The previous deliverables identify potential value for establishments through publication performance and aggregated demand information. They do not establish a pricing model or demonstrate willingness to pay.

The proposed model is to keep food discovery and basic publication accessible while offering optional paid analytics to establishments.

| Component | Proposed approach |
|---|---|
| **Student access** | Free access to menu discovery, comparison, location information, and reporting. |
| **Basic establishment participation** | Free establishment profile, daily menu publication, and basic publication performance information. |
| **Paying customer** | Establishment owners or managers who find additional value in more detailed performance and demand analysis. |
| **Revenue mechanism** | An optional monthly subscription for advanced analytics. |
| **Paid value** | Historical publication trends, comparisons across an establishment's own posts, and aggregated insights into food categories, price ranges, and periods attracting student attention. |
| **Main costs to assess** | Application hosting, image storage, data processing, maintenance, moderation, and establishment onboarding and support. |

This proposal builds on two elements already documented in MS4:

- **PAS 4:** a performance view showing publication impressions, openings, and arrival confirmations.
- **The Type 4 business question:** aggregated information about food categories and price ranges that attract student attention, potentially useful to restaurants or vendors considering opportunities near campus.

Source: [MS4 — PAS and Business Questions](https://github.com/EstebanRojas01/Moviles/wiki/MS4).

Free basic participation is proposed to lower the initial effort required to join and maintain current publications. The paid tier would need to provide useful additional analysis beyond those basic capabilities.

Before adopting this model, the team would need to validate:

1. Whether owners would publish and update menus consistently.
2. Which additional insights would support decisions they actually make.
3. Whether they would pay for those insights and at what price.
4. Whether the application could collect enough reliable interaction data to produce useful aggregated reports.

No subscription price, revenue forecast, or willingness-to-pay result is assumed at this stage.
---

## 2. Problems, Alternatives and Solutions

This section consolidates the ten PAS hypotheses developed in [MS4][pas-ms4], preserving two contributions per team member.

Each entry identifies a problem, alternative approaches, a proposed solution, and its rationale. The evidence basis distinguishes interview findings from anticipated operational or contextual risks.

All proposed solutions remain design hypotheses. Interview evidence supports the underlying needs; their effectiveness requires subsequent evaluation. Alternatives include documented current practices and, for anticipated product risks, design approaches considered by the team.

### 2.1 Juan Esteban Rojas Castañeda

#### PAS-01 — Menu Information Changes Before Expiration

| Field | Description |
|---|---|
| **Problem** | A menu publication may become inaccurate before its validity window ends. A dish could sell out or its price could change while students still see the original information. |
| **Alternatives** | Rely on automatic expiration; depend on establishments manually updating every change; or allow students to report discrepancies after visiting. |
| **Solution hypothesis** | Provide a quick reporting option for unavailable dishes or price discrepancies. Flag affected publications and reduce their visibility, identifying the information as a reported change pending confirmation. |
| **Rationale** | Student reports could warn others about changes that time-based expiration alone cannot detect. |
| **Evidence basis** | Anticipated information-maintenance risk identified in MS4 PAS 1. Interview 6 supports the need for current menus and prices, but does not validate this reporting mechanism. |

#### PAS-02 — Missing Daily Publications

| Field | Description |
|---|---|
| **Problem** | An establishment may forget or delay publishing its daily menu. Without an explicit status, students could interpret the missing publication as an absence of food options. |
| **Alternatives** | Leave the listing empty; remind establishments to publish; or display an explicit status when no current menu exists. |
| **Solution hypothesis** | Send registered establishments a daily publication reminder and display “No menu published today” when a current publication is missing. Maintain opening status separately. |
| **Rationale** | Reminders could support consistent publishing, while an explicit status helps students understand what information is available. |
| **Evidence basis** | Publication consistency is an operational hypothesis from MS4 PAS 2. Santiago's account of uncertainty about evening options motivates clearer availability information ([I6-S3][pas-i6]). |

### 2.2 Camilo Andres Molina Plata

#### PAS-03 — Recognizing the Establishment on Arrival

| Field | Description |
|---|---|
| **Problem** | A student may know an establishment's name and still struggle to recognize its entrance, spending additional time searching after choosing where to eat. |
| **Alternatives** | Follow an address using an external map; consult descriptions or photographs shared by previous visitors; require complete location references during registration; or allow optional references and identify missing information. |
| **Solution hypothesis** | Allow establishments to add a precise location reference, storefront photograph, and entrance description. Display available references alongside menu publications and indicate which details are missing. Keep supplementary location references optional during registration. |
| **Rationale** | Visual and location references could help students recognize the correct entrance while keeping initial registration manageable for establishments. |
| **Evidence basis** | Allison described difficulty locating a recommended establishment because its facade and signage were unclear ([I3-S3][pas-i3]). The proposed registration approach remains a design choice. |

#### PAS-04 — Understanding the Results of Publishing

| Field | Description |
|---|---|
| **Problem** | Establishment owners may be reluctant to maintain daily publications if they cannot observe whether students interact with them. The effect on continued participation remains uncertain. |
| **Alternatives** | Provide no performance feedback; send periodic summaries outside the application; or offer a basic performance view within UniEat. |
| **Solution hypothesis** | Provide a free basic dashboard showing each publication's impressions, detail openings, and student-reported arrivals. Present each metric with a clear definition. |
| **Rationale** | Visible engagement information could help owners assess the usefulness of publishing and identify posts that attract attention. These metrics describe application interactions and reported visits. |
| **Evidence basis** | Establishment-participation hypothesis from MS4 PAS 4. It requires validation with owners. Free basic metrics are consistent with the proposed business model in Section 1.6. |

### 2.3 Kevin David Alvarez Romero

#### PAS-05 — Comparing Options Under Multiple Constraints

| Field | Description |
|---|---|
| **Problem** | Students with limited breaks need food options compatible with their budget, location, available time, and dietary requirements. Gathering this information from several sources makes comparison difficult. |
| **Alternatives** | Ask friends, consult reviews or social media, walk between establishments, or return to a familiar option. These practices appear in the food-related interviews. |
| **Solution hypothesis** | Filter out expired publications and order the remaining options using the student's selected constraints and available menu information. Explain the matching criteria and identify missing information. Treat time compatibility as an estimate dependent on available travel and waiting information. |
| **Rationale** | Comparing relevant publications in one place could reduce the effort required to identify a suitable option. |
| **Evidence basis** | Cristal and Allison described price and location criteria ([I1-S3][pas-i1], [I3-S1][pas-i3]). Santiago described a group struggling to reconcile budget and vegetarian requirements ([I6-S2][pas-i6]). |

#### PAS-06 — Uncertainty About Waiting Time

| Field | Description |
|---|---|
| **Problem** | A menu and price may fit a student's needs, but a long queue can make the establishment impractical within the available break. Discovering the queue after walking there adds further time pressure. |
| **Alternatives** | Inspect the queue in person, ask friends about current conditions, leave after seeing the line, or choose another establishment along the route to class. |
| **Solution hypothesis** | Add a waiting-time estimate to current menu publications using recent student reports and historical reports from comparable periods. Reduce the influence of older reports, display information freshness, and show “Insufficient information” when an estimate cannot be supported. |
| **Rationale** | An estimate could help students consider waiting conditions before travelling and reduce avoidable changes of destination. |
| **Evidence basis** | Santiago abandoned a queue and chose a vendor on his way to class. He identified line length as a decisive factor ([I6-S1, I6-Q2, I6-Q9][pas-i6]). The estimation method remains unvalidated. |

### 2.4 Juan Jose Murillo Aristizabal

#### PAS-07 — Comparable Menu Information

| Field | Description |
|---|---|
| **Problem** | Students need comparable food and price information. If publications use unrestricted text, inconsistent descriptions may make reliable filtering and comparison difficult. |
| **Alternatives** | Use free-text menus and require manual comparison; extract categories and prices from text; or collect information through a structured publication form. |
| **Solution hypothesis** | Provide structured fields for dishes, category, price or clearly identified price range, and dietary information. Allow establishments to indicate when dietary information is unknown. Use these fields consistently in filters and comparisons. |
| **Rationale** | Consistent fields could make publications easier to compare and reduce ambiguity in search results. |
| **Evidence basis** | Price and food-type needs appear in [I1-S3][pas-i1]; dietary comparison appears in [I6-S2 and I6-Q4][pas-i6]. Inconsistent free-text publications are an anticipated design risk from MS4 PAS 7. |

#### PAS-08 — Confidence in Published Information

| Field | Description |
|---|---|
| **Problem** | Students seek reassurance before choosing unfamiliar establishments. A publication alone may not provide enough confidence that its information matches what they will find. |
| **Alternatives** | Consult friends and external reviews, as described in the interviews; moderate publications before displaying them; or collect confirmations from students after their visits. |
| **Solution hypothesis** | Provide a menu-information accuracy score based on recent post-visit confirmations. Show the number of confirmations supporting it and display “Insufficient confirmations” for establishments without enough evidence. |
| **Rationale** | Feedback about whether publications matched visitors' experiences could help students assess information reliability. The score would describe menu-information accuracy, separately from food quality. |
| **Evidence basis** | Allison described consulting reviews, videos, comments, and recommendations ([I3-S4][pas-i3]). These findings support the need for confidence; the scoring mechanism is the hypothesis proposed in MS4 PAS 8. |

### 2.5 Samuel David Rozen Mogollon

#### PAS-09 — Access During Connectivity Interruptions

| Field | Description |
|---|---|
| **Problem** | A student consulting the feed during a short break may encounter a slow or unavailable connection. Failure to retrieve publications could prevent comparison when the information is needed. |
| **Alternatives** | Require an active connection and display an error; retry requests until connectivity returns; or display a locally stored copy of the last successfully loaded feed. |
| **Solution hypothesis** | Store the last successfully retrieved feed and display it during connectivity interruptions. Show its retrieval time, hide publications whose validity windows have ended, and refresh the information when connectivity returns. |
| **Rationale** | A dated local copy could preserve access to useful information during an interruption. Its displayed age helps students assess how current it is. |
| **Evidence basis** | Contextual design hypothesis from MS4 PAS 9. Network congestion, switching conditions, and their frequency have not been measured. Cached publications may have changed since retrieval even if their validity windows remain open. |

#### PAS-10 — Knowing Accepted Payment Methods

| Field | Description |
|---|---|
| **Problem** | A student could select an establishment that matches their food preferences and budget but arrive with a payment method the establishment does not accept. |
| **Alternatives** | Check accepted methods on arrival; consult information reported by previous visitors; or obtain the information directly from establishments through their profiles. |
| **Solution hypothesis** | Include accepted payment methods in the establishment profile, display them with menu publications, and support filtering by payment method. Allow establishments to update the field and students to report discrepancies. |
| **Rationale** | Making payment information available before travelling could help students identify another practical constraint during comparison. |
| **Evidence basis** | Anticipated compatibility risk from MS4 PAS 10. The existing food-related interviews do not establish the prevalence of payment restrictions or their impact. This hypothesis requires further validation. |

---

**Research references**

- **Interview 1 — Cristal:** conducted by Juan Esteban Rojas Castañeda.
- **Interview 3 — Allison:** conducted by Kevin Alvarez.
- **Interview 6 — Santiago:** conducted by Camilo Molina.
- Evidence codes preserve the identifiers used in the previous deliverables.

[pas-ms4]: https://github.com/EstebanRojas01/Moviles/wiki/MS4#3-problems-alternative-solution-pas-hypotheses-2-pts
[pas-i1]: https://github.com/EstebanRojas01/Moviles/wiki/MS2#situations--interview-1
[pas-i3]: https://github.com/EstebanRojas01/Moviles/wiki/MS2#situations--interview-3
[pas-i6]: https://github.com/EstebanRojas01/Moviles/wiki/MS3#65-evidence-key--interview-6-santiago

---

## 3. Context Canvas

### 3.1 Complete Context Canvas
<!-- Incluir todos los campos de la plantilla MS3-O1
     mencionada en la guía. -->

[Insert readable Context Canvas image]

**Original / full-resolution file:** [Enlace]

### 3.2 Contextual Constraints and Design Implications
<!-- Precisar las restricciones del contexto real de uso
     y cómo afectan las decisiones de diseño. -->

**Authors:** [Responsables]

---

## 4. Personas

<!-- Mínimo: 2 prospective personas + 1 analytics persona.
     Usar la plantilla proporcionada por el curso.
     En cada persona: fuentes y responsables. -->

### 4.1 Alex — The Between-Classes Explorer

### 4.2 Diego — The Between-Buildings Improviser

### 4.3 Analytics Persona — Don Álvaro

<!-- Incorporar mayor precisión demográfica y tecnológica:
     dispositivo, sistema operativo y habilidades relevantes,
     aclarando qué está respaldado y qué es supuesto de diseño.

     Revisar pain points duplicados y correspondencia entre
     personas, mapas de empatía y entrevistas citadas. -->

---

## 5. Empathy Maps

<!-- Mínimo: 4 mapas; actualmente existen 5.
     Cada mapa debe incluir Thinks, Sees, Feels y Does,
     relacionados con el problema seleccionado.
     Añadir fuentes, autor e imagen legible con enlace al original. -->

### 5.1 The Time-Squeezed Explorer

### 5.2 The Habit Loyalist

### 5.3 The Diligent Verifier

### 5.4 The Overwhelmed Comparer

### 5.5 The Between-Buildings Improviser

<!-- Revisar especialmente los supuestos de solución del mapa 4.
     Cada perspectiva debe tener respaldo identificable;
     no presentar inferencias como declaraciones de entrevistados. -->

---

## 6. Business Questions

<!-- Total requerido: 14 preguntas.
     Revisar la clasificación de las preguntas existentes,
     especialmente las Type 2 señaladas en el feedback. -->

### 6.1 Type 1 — 2 Questions

### 6.2 Type 2 — 4 Questions

### 6.3 Type 3 — 4 Questions

### 6.4 Type 4 — 2 Questions

### 6.5 Type 5 — 2 Questions

<!-- Para cada pregunta documentar:
     ID, pregunta, tipo y justificación, destinatario del resultado,
     datos necesarios, decisión o acción que permite y autor.
     Mantener los mismos IDs en el VD Map. -->

---

## 7. Value-Driven Map

### 7.1 Complete VD Map
<!-- Actualizar el mapa existente para incluir las 14 preguntas. -->

[Insert readable VD Map image]

**Original / full-resolution file:** [Enlace]

### 7.2 Data Sources and Availability
<!-- Las fuentes deben poder obtenerse mediante la solución
     diseñada o ser públicamente accesibles. -->

### 7.3 Business Question Traceability

| BQ ID | Data Sources | Processing | Visualization / Output |
|---|---|---|---|
| BQ-01 | | | |

<!-- Completar la trazabilidad de las 14 preguntas. -->

**Authors:** [Responsables]

---

## 8. Functional Scenarios

<!-- Mínimo: 10 escenarios.
     Mantener el framework exigido por la guía. -->

| ID | User Action | System Response | Execution Context | Author |
|---|---|---|---|---|
| FS-01 | | | | |

<!-- Completar hasta FS-10.
     Cubrir las funciones y actores del alcance definido. -->

---

## 9. Quality Scenarios

<!-- Mínimo: 10 escenarios.
     Para cada escenario, utilizar la siguiente ficha. -->

### QS-01 — [Scenario Name]

- **Quality attributes:**
- **App status and context:**
- **Changes in the context:**
- **System reaction:**
- **Author:**

<!-- Repetir hasta QS-10.
     Formular reacciones concretas y verificables. -->

---

## 10. Ethics Video

**Video link:** [Enlace]
**Duration:** [Entre 5 y 10 minutos]
**Participants:** [Integrantes]

### 10.1 Ethical Considerations Addressed
<!-- Resumir los aspectos tratados conforme al syllabus
     y a la hoja de competencias. -->

### 10.2 Video Index
<!-- Incluir temas y marcas de tiempo para facilitar la revisión. -->

---

## 11. Collaboration and Project Management

### 11.1 Sprint Planning and Kanban Board

- **GitHub Project / Kanban:** [Enlace]
- **Sprint milestone:** [Enlace]
- **Issues:** [Enlace]

### 11.2 Individual Contributions

| Team Member | Contribution / Artifact | Evidence |
|---|---|---|
| [Nombre] | | [Issue, commit, PR o historial de wiki] |

### 11.3 Review and Integration Evidence
<!-- Enlazar evidencias reales de revisiones, aprobaciones,
     integración de cambios y seguimiento de tareas. -->

---

## 12. Supporting Evidence and References

### 12.1 Research Evidence

- [MS2 — Interviews, Situations and Journey Maps](https://github.com/EstebanRojas01/Moviles/wiki/MS2)
- [MS3 — Additional Interview and Research Synthesis](https://github.com/EstebanRojas01/Moviles/wiki/MS3)

<!-- Crear un índice de las evidencias relevantes para comida,
     con participante o identificador, entrevistador y enlace directo.
     Enlazar únicamente journey maps pertinentes al problema elegido. -->

### 12.2 Design Process and Previous Artifacts

- [MS3 — Brainstorming, Decision Process and Solution](https://github.com/EstebanRojas01/Moviles/wiki/MS3)
- [MS4 — PAS, Context Canvas, Analytics and VD Map](https://github.com/EstebanRojas01/Moviles/wiki/MS4)

### 12.3 Feedback Resolution Log
<!-- Sección recomendada para mostrar las correcciones. -->

| Source | Feedback | Change Made | Updated Section / Evidence |
|---|---|---|---|
| MS2 | | | |
| MS3 | | | |
| MS4 | | | |

### 12.4 References and Original Files
<!-- Reunir las fuentes citadas y los originales de los diagramas. -->