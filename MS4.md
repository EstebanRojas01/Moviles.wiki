## 1. Problem and Solution Descriptions

**Problem:** University students looking for food near campus have no centralized or current source showing what establishments are offering to eat *today*. Menus and prices change daily, but this information isn't captured by Google Maps, generic reviews, or word of mouth — by the time a student needs it, it's either outdated or simply missing.

**Solution:** Daily menu feed, a shared mobile feed where establishments near campus publish their current daily menu — dish, approximate price, publication time, and location — so students can compare available alternatives in one place. Its main smart component compares the post's timestamp against the current date and time to automatically hide or flag expired menus, and students can report changes to keep the feed accurate throughout the day.

---

## 2. Analytics Persona (1 pt)

<img width="700" src="https://github.com/user-attachments/assets/4e319dd6-551b-48d8-bf23-0bdb680c9fcd" alt="Analytics Persona — Don Álvaro" />

---

## 3. Problems-Alternative-Solution (PAS) Hypotheses (2 pts)

<!-- 
Minimum 10 (2 per team member). Each PAS = a specific problem within the Daily
menu feed solution + an alternative approach + a concrete solution hypothesis.
Use the template from the course slides — verify field names match exactly.
-->

### Juan Esteban Rojas Castañeda

**PAS 1**
- Problem: A menu post can become inaccurate during the day even before it expires — an item sells out or the price changes, but the post still shows as valid.
- Alternative: (a) rely only on the automatic time-based expiration; (b) let students flag a specific item as unavailable; (c) require establishments to manually update the post in real time.
- Solution: Add a quick "this item is no longer available" report option for students, which lowers the post's visibility before its full expiration window ends.

**PAS 2**
- Problem: An establishment may forget or delay posting its daily menu, leaving a silent gap that looks the same as "nothing to eat here today" to students browsing the feed.
- Alternative: (a) do nothing and let the gap go unnoticed; (b) send the establishment a daily reminder to post; (c) show an explicit "no menu posted today" state instead of just an empty listing.
- Solution: Send a consistent daily reminder notification to registered establishments each morning, and mark unposted venues explicitly instead of leaving them blank.

### Camilo Andres Molina Plata

**PAS 3**
- Problem: [TO COMPLETE]
- Alternative: [TO COMPLETE]
- Solution: [TO COMPLETE]

**PAS 4**
- Problem: [TO COMPLETE]
- Alternative: [TO COMPLETE]
- Solution: [TO COMPLETE]

### Kevin David Alvarez Romero

**PAS 5**
- Problem: [TO COMPLETE]
- Alternative: [TO COMPLETE]
- Solution: [TO COMPLETE]

**PAS 6**
- Problem: [TO COMPLETE]
- Alternative: [TO COMPLETE]
- Solution: [TO COMPLETE]

### Juan Jose Murillo Aristizabal

**PAS 7**
- Problem: [TO COMPLETE]
- Alternative: [TO COMPLETE]
- Solution: [TO COMPLETE]

**PAS 8**
- Problem: [TO COMPLETE]
- Alternative: [TO COMPLETE]
- Solution: [TO COMPLETE]

### Samuel David Rozen Mogollon

**PAS 9**
- Problem: [TO COMPLETE]
- Alternative: [TO COMPLETE]
- Solution: [TO COMPLETE]

**PAS 10**
- Problem: [TO COMPLETE]
- Alternative: [TO COMPLETE]
- Solution: [TO COMPLETE]

---

## 4. Context Canvas (3 pts)

<!-- 
Frames the solution in its business/data context: who decides, what data exists,
what's currently known vs. unknown. Use the official template from Chapter 3 of
the book — fields below are a placeholder structure, verify against the real one.
This is a consolidation task — better done by 1-2 people once individual parts
(PAS, personas) are ready. Suggested owners: Kevin + Samuel
-->

**Decision-maker(s):** [TO COMPLETE]
**Business objective:** [TO COMPLETE]
**Users/Stakeholders:** [TO COMPLETE]
**Available data sources:** [TO COMPLETE]
**Key metrics of interest:** [TO COMPLETE]
**Known constraints/assumptions:** [TO COMPLETE]

---

## 5. Business Questions (3 pts)

<!-- 
Exactly 10 total, split by type (already defined by the professor):
Type 1 (1): App's telemetry
Type 2 (4): Direct user experience improvement
Type 3 (3): New or deprecated/updated features
Type 4 (1): Benefits from data
Type* (1): combination of two or more types
2 questions per person, assigned below.
-->

### Juan Esteban Rojas Castañeda

- **Type 2 (Direct user experience improvement):** Do students who view a menu post within the first hour after it's published report it as outdated less often than those who view it later — suggesting that menu freshness directly reduces friction in their decision-making?

- **Type 3 (New or deprecated/updated features):** Would adding a "still accurate" confirmation button (letting students confirm a menu is still correct, not just report it as outdated) reduce false expirations and increase trust in the feed compared to only having a "report outdated" option?

### Camilo Andres Molina Plata
- **Type 2:** [TO COMPLETE]
- **Type 2:** [TO COMPLETE]

### Kevin David Alvarez Romero
- **Type 2:** [TO COMPLETE]
- **Type 3:** [TO COMPLETE]

### Juan Jose Murillo Aristizabal
- **Type 3:** [TO COMPLETE]
- **Type 4:** [TO COMPLETE]

### Samuel David Rozen Mogollon
- **Type 1:** [TO COMPLETE]
- **Type\*:** [TO COMPLETE]

---

## 6. VD Map (1 pt)

<!-- 
Visualization-Data Map. Must cover all 10 business questions above. Each row:
which question, what data source answers it (must come from the solution itself
or be publicly available), and what visualization would represent it.
Depends on Section 5 being complete first — do this last. Suggested owner: whoever
did the Context Canvas, for consistency.
-->

| # | Business Question | Type | Data Source | Visualization |
|---:|---|---|---|---|
| 1 | [TO COMPLETE] | 1 | [TO COMPLETE] | [TO COMPLETE] |
| 2 | [TO COMPLETE] | 2 | [TO COMPLETE] | [TO COMPLETE] |
| 3 | [TO COMPLETE] | 2 | [TO COMPLETE] | [TO COMPLETE] |
| 4 | [TO COMPLETE] | 2 | [TO COMPLETE] | [TO COMPLETE] |
| 5 | [TO COMPLETE] | 2 | [TO COMPLETE] | [TO COMPLETE] |
| 6 | [TO COMPLETE] | 3 | [TO COMPLETE] | [TO COMPLETE] |
| 7 | [TO COMPLETE] | 3 | [TO COMPLETE] | [TO COMPLETE] |
| 8 | [TO COMPLETE] | 3 | [TO COMPLETE] | [TO COMPLETE] |
| 9 | [TO COMPLETE] | 4 | [TO COMPLETE] | [TO COMPLETE] |
| 10 | [TO COMPLETE] | * | [TO COMPLETE] | [TO COMPLETE] |