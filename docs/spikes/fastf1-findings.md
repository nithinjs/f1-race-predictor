# Spike findings: exploring FastF1 data (Issue #4)

**Goal:** Find out whether FastF1 gives us enough data to predict F1 race results, before and after qualifying.
**Notebook:** `notebooks/01_fastf1_exploration.ipynb`
**Tested on:** FastF1 3.8.3, Python 3.14, seasons 2022, 2023 and 2024 (race results), plus the 2024 Australian GP qualifying session.

## Decision: GO (results-based model), with one limitation

- **GO:** Race results, grid positions, finishing status, points and qualifying times load reliably. This is enough to build a first prediction model.
- **NOT AVAILABLE FOR NOW:** Lap times, tyres, pit stops, weather and telemetry. F1's live-timing source returns HTTP 401 (Unauthorised), and FastF1's backup mirror has no data.
- **Next:** Build v1 features from results data only. Evaluate OpenF1 as a backup source for lap and pit-stop data later.

## 1. What data is available?

- Race results load for every race in 2022, 2023 and 2024.
- Each race gives one row per driver with: driver code, team, grid position, finishing position, classified position, status and points.
- Qualifying sessions give Q1, Q2 and Q3 lap times.
- Older seasons were not tested in this spike. Results should be available further back through the Jolpica API, but this needs checking in the data pipeline issue.

## 2. Which fields could become features?

| Feature idea | Source column | Available before qualifying? |
|---|---|---|
| Driver's recent finishing positions | Position, ClassifiedPosition | Yes |
| Team's recent form | TeamName, Points | Yes |
| Championship standings | Points (summed) | Yes |
| Reliability / DNF rate | Status | Yes |
| Circuit (e.g. overtaking difficulty) | EventName | Yes |
| Grid position | GridPosition | **No, after qualifying only** |
| Qualifying pace (gap to pole) | Q1, Q2, Q3 | **No, after qualifying only** |

## 3. How long does loading take, and how much space?

- One season of results takes about 75 to 93 seconds (about 3.5 to 4 seconds per race).
- Loading from the cache is **not much faster**. When 2023 was loaded a second time, entirely from cache, it still took 75 seconds.
- So most of the time is FastF1 retrying the blocked live-timing source, not downloading results.
- Three seasons of results use only 1.6 MB of cache. Disk space is not a concern.
- To try later: `backend='ergast'` may skip the live-timing calls and load faster.

## 4. Data quality issues

**Missing and blocked data**
- Session info and extended driver info fail to load on every race (live-timing returns HTTP 401).
- Q2 and Q3 times are blank (NaT) for drivers knocked out earlier. These blanks are meaningful and must not be filled with 0 or an average.

**DNFs and classification**
- Status shows "Retired" but not the reason (engine, crash, brakes).
- A driver who retires after completing 90% of the race is still classified (e.g. Russell, Australia 2024: retired, classified 17th).
- The Position column gives every driver a number, even non-classified retirements. Use ClassifiedPosition and Status together to identify real DNFs.
- "Lapped" drivers finished the race and are not DNFs.

**Things that change over time**
- The points system changes (the fastest-lap point was dropped from 2025). Finishing position is a safer prediction target than points.
- Team names change between seasons (e.g. "RB F1 Team", "Sauber"). Each team needs one consistent name when combining seasons.
- The number of races per season changes (22 in 2022 and 2023, 24 in 2024).
- The number of drivers per race is not always 20 (19 in Australia 2024).
- Qualifying position is not always the starting position, because of grid penalties (e.g. Pérez qualified 3rd but started 6th in Australia 2024).

## 5. Data leakage rules

- Grid position, qualifying position and Q1/Q2/Q3 times are only known after qualifying.
- The **post-qualifying** model may use them. The **pre-qualifying** model must not.
- All models must be evaluated with a time-based split (train on past races, test on later races), as required by NFR-04.

## 6. Open decisions (for later issues)

- **How to handle DNFs in training:** keep them, remove them, or predict them separately with a two-step model.
- **Training window:** compare all years vs 2022 onwards vs the 2026 rules era only, by testing on recent races.
- **Current season:** the loader must skip rounds that have not happened yet.
- **Backup data source:** test whether OpenF1 provides lap and pit-stop data.

## 7. Risks

- **FastF1 is community-maintained and depends on F1's unofficial sources.** Access can change without warning, as the HTTP 401 shows. Our design reduces this risk: the app reads from its own database (NFR-03), not directly from FastF1.