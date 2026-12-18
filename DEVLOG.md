# Development log: F1 Race Predictor

A short record of each sprint: what was planned, what got done, and what I learned.
Sprints are two weeks long. Note: Sprint 0 = Iteration 1 on the GitHub board, Sprint 1 = Iteration 2, and so on.

---

## Retro template (copy for each sprint)

### Sprint X (dates)
**Goal:**
**Done:**
**Not done / carried over:**
**Velocity:** planned hours vs completed hours

**What went well**
-

**What didn't go well**
-

**What I'll change next sprint**
-

---

## Sprint 0 (17–30 Oct)
**Goal:** Set up the project foundations.
**Done:** Project charter (#1), local dev environment (#2), requirements with 23 user stories (#3). All merged through branch → PR → merge.
**Not done / carried over:** FastF1 spike (#4), architecture draft (#5), devlog (#6).
**Velocity:** 12 of 31 planned hours.

**What went well**
- Clear scope: two predictions per race (pre- and post-qualifying), which avoids data leakage.
- Every change went through a branch and pull request, even working solo.

**What didn't go well**
- I planned far more than I could finish (31 hours planned, 12 completed).

**What I'll change next sprint**
- Plan using real velocity, not optimism.
- Don't extend sprints. Carry unfinished work forward instead.

---

## Sprint 1 (31 Oct – 13 Nov)
**Goal:** Complete the FastF1 data spike (#4).
**Done:** Spike set up: branch, virtual environment, pinned packages, and a defined spike goal with an 8-hour timebox.
**Not done / carried over:** #4, #5, #6.
**Velocity:** Not tracked.

**What went well**
- The spike was given clear questions and a timebox before starting, so it wouldn't turn into endless exploring.

**What didn't go well**
- I was unwell for about two weeks and lost most of the sprint.

**What I'll change next sprint**
- Re-plan honestly after time is lost, instead of trying to catch up everything at once.

---

## Sprint 2 (14–27 Nov)
**Goal (re-planned on 20 Nov):** Finish the spike (#4). #5 and #6 became stretch goals.
**Done:** Most of the spike: explored one race, checked how DNFs and qualifying are recorded, and found a data-source blocker.
**Not done / carried over:** #4 (nearly finished), #5, #6.
**Velocity:** Not tracked.

**What went well**
- Reduced the sprint to one achievable goal after the illness.
- Diagnosed a real data problem: F1's live-timing source returns HTTP 401, so lap, tyre and pit data are unavailable. I confirmed it was not my code or network, and noted the impact.

**What didn't go well**
- Missed the re-planned goal by a few days.
- The blocker added investigation time I hadn't planned for.

**What I'll change next sprint**
- Keep timeboxing investigations, so a blocker gets logged and worked around instead of eating the whole sprint.

---

## Sprint 3 (28 Nov – 11 Dec)
**Goal:** Finish the spike (#4), then the devlog (#6) and architecture draft (#5).
**Done:** All three, plus one extra issue:
- #4 FastF1 spike, merged (PR #10): full-season loading for 2022–2024, a reusable `load_season_results(year)` function, and a findings note with a GO decision for a results-based model.
- #6 devlog and retro template, merged (PR #11).
- #5 system architecture, merged: data-flow diagram, six parts mapped to requirement IDs, race-weekend timeline, decisions A1–A6.
- #13 database design (added mid-sprint), merged: ERD with 10 tables, decisions DB1–DB13, and the rules the database enforces.
 
**Not done / carried over:** Nothing. The sprint review and retro (#17) were skipped and done late, on 19 Dec.
**Velocity:** 25 planned hours completed (#4, #5, #6 and #13). The first sprint with nothing carried over.
 
**What went well**
- Finished every issue in the sprint, after carrying #4–#6 over twice.
- Design reviews caught real problems before any code was written: the model was drawn in the wrong place in the architecture diagram, and the database couldn't show a driver's team before a race. Both were fixed in review.
- Every requirement and design decision has an ID, so each table and component traces back to a user story.
 
**What didn't go well**
- Skipped the end-of-sprint review and retro, so Sprint 4 started without a re-plan.
- The project is about 2 sprints behind the charter's timeline. The API and first web page were planned for this sprint.
 
**What I'll change next sprint**
- Treat the review and retro as a task on the board, done on the last day of the sprint, not "if there's time".
- Plan around real availability: Sprint 4 covers Christmas, so only two issues are planned (#15, #16).
 
---
 
## Sprint 4 (12–25 Dec), in progress
**Goal:** Database running locally and past seasons loaded.
**Planned:** #15 PostgreSQL setup and tables (6 h), #16 data pipeline backfill (8 h).
 
 
# Part 2: docs/project-charter.md
 
Replace the table in "## 8. Timeline" with this:
 
---
 
| Sprint | Dates | Goal |
|---|---|---|
| 0 | 17 – 30 Oct | Charter, requirements, GitHub board  |
| 1 | 31 Oct – 13 Nov | Data spike started (lost to illness) |
| 2 | 14 – 27 Nov | Data spike  |
| 3 | 28 Nov – 11 Dec | Architecture, database design, devlog  |
| 4 | 12 – 25 Dec | Local database + data pipeline backfill |
| 5 | 26 Dec – 8 Jan | Finish pipeline + baseline model |
| 6 | 9 – 22 Jan | API + first web page (end-to-end working) |
| 7 | 23 Jan – 5 Feb | Predictions page + About Me + CI/CD |
| 8 | 6 – 19 Feb | AWS deployment + v1 launch |
| 9+ | Feb onward | Power BI report, better model, RAG chatbot (v2) |
 
> **Re-planned on 19 Dec (Sprint 3 retro):** the original plan assumed the database and pipeline would be done in Sprint 1. Illness and the data-source blocker moved everything about two sprints later. To keep a live v1 before the 2027 season, the Power BI report moves after v1.