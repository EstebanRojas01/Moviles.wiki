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

- **Problem:** Students with short breaks need to identify a food option that simultaneously fits their budget, available time, location, and dietary requirements. However, this information is currently scattered across friends, social media, generic reviews, and physical exploration, making comparison slow and uncertain.
- **Alternatives:** Students currently ask friends for recommendations, search across Google reviews or social media, walk between establishments to compare options in person, or return to a familiar place when the search requires too much time and effort.
- **Solution:** Provide a relevance-ordered view of today's valid menu publications. The feed filters out expired posts and ranks the remaining alternatives according to the student's selected budget, dietary requirements, current location, and available minutes. Each result explains which constraints it satisfies.

**PAS 6**

- **Problem:** Knowing today's menu and price is not enough for students with limited breaks because the publication does not indicate the current queue or expected service time. A student may select an apparently suitable establishment, walk there, find a long line, and lose a significant part of the available break.
- **Alternatives:** Students currently walk to the establishment to inspect the line, ask friends whether the place is crowded, abandon the establishment after arriving, or choose whatever alternative is already on the way to their next class.
- **Solution:** Add a crowd-updated waiting-time indicator to each current menu publication. The estimate uses recent student reports and historical reports from the same time of day, while older reports automatically lose relevance so that the displayed estimate reflects current conditions.

### Juan Jose Murillo Aristizabal

**PAS 7**
- **Problem:** Establishments write their menu as free text, so the same dish or dietary condition gets written differently from one post to the next. Interview participants said they think about food type and price before trying somewhere new, and one asked directly for a list of places with approximate prices, but free text makes that kind of comparison hard to build.
- **Alternative:** Leave menus as free text and let students read and compare each post by hand, or guess structure from the text after it's posted, using keyword matching, or ask establishments to fill in a short form with fixed fields before the post goes live.
- **Solution:** A structured posting form for establishments, with required fields for category, price range, and dietary tags, so every post in the feed can actually be filtered and compared instead of just read one by one.

**PAS 8**
- **Problem:** Before trying somewhere new, students look for signs it'll be worth it. Interview participants described checking Google reviews, TikTok, and comments, or relying only on what a friend has told them. A new establishment on the daily menu feed starts with none of that, so a good post can still get skipped simply because nobody has vouched for it yet.
- **Alternative:** Give no trust signal at all and let students build confidence through trial and error, or have a moderation team check each post before it goes live, or let students confirm after their visit whether the post matched what they found, and turn that into a visible score.
- **Solution:** Add a simple accuracy score to each establishment, built from how often recent visitors confirm a post matched reality, so new or unknown places on the feed carry some of the reassurance a friend's recommendation gives today.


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

- **Type 2 (Direct user experience improvement):** Which currently valid menu publication should UniEat place first for a student, given their selected budget, dietary requirements, current location, and available minutes, so that they can choose a feasible option without manually comparing every publication?

- **Type 3 (New or deprecated/updated features):** Would adding a crowd-updated waiting-time indicator to menu publications reduce the percentage of selections followed within ten minutes by either a "line too long" report or the selection of a different establishment, compared with the current feed without that indicator?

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
| 5 | Which currently valid menu publication should UniEat place first for a student, given their selected budget, dietary requirements, current location, and available minutes, so that they can choose a feasible option without manually comparing every publication? | 2 | Current valid menu publications: dish, price, dietary tags, publication and expiration timestamps, establishment coordinates; student-selected budget, dietary requirements and available minutes; device location with permission | Personalized ranked feed with a highlighted top recommendation and an explanation of the constraints it satisfies |
| 6 | [TO COMPLETE] | 3 | [TO COMPLETE] | [TO COMPLETE] |
| 7 | Would adding a crowd-updated waiting-time indicator to menu publications reduce the percentage of selections followed within ten minutes by either a "line too long" report or the selection of a different establishment, compared with the current feed without that indicator? | 3 | A/B-test cohort, initial and subsequent menu selections, interaction timestamps, "line too long" reports and waiting-time indicator interactions | Comparative bar chart showing reselection or long-line-report rates for the feed with and without the waiting-time indicator |
| 8 | [TO COMPLETE] | 3 | [TO COMPLETE] | [TO COMPLETE] |
| 9 | [TO COMPLETE] | 4 | [TO COMPLETE] | [TO COMPLETE] |
| 10 | [TO COMPLETE] | * | [TO COMPLETE] | [TO COMPLETE] |