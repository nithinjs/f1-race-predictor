# System architecture — F1 Race Predictor

**Version:** 0.1 (draft)  **Issue:** #5  **Owner:** Nithin JS  **Related:** [Project charter](project-charter.md) · [Requirements](requirements.md) · [FastF1 spike findings](spikes/fastf1-findings.md)

> This document shows how the parts of the system fit together and why. It is a living document: it will be updated as each part is built. The detailed database design gets its own document later.

---

## 1. The big picture

```mermaid
flowchart LR
    J[("Jolpica-F1 API<br/>(via FastF1)")] --> L
    subgraph P["Data pipeline (Python, scheduled)"]
        L["1. Load and clean<br/>new results"]
        F["2. Build features<br/>from past + new data"] --> M["3. ML model predicts"]
    end
    L -->|save results| DB[("PostgreSQL<br/>database")]
    DB -->|read history| F
    M -->|save predictions| DB
    DB -.->|past data| T["Model training<br/>(occasional)"]
    T -.->|new model version| M
    DB <--> API["FastAPI<br/>backend"]
    API <--> W["React<br/>website"]
    W <--> U(("Fans and<br/>recruiters"))
```

Data flows in **one direction**: from the outside source, through the pipeline, into our own database, and out to the website through the API.

The model has two jobs at different times:
- **Predicting** (solid arrows): runs inside the pipeline every race weekend. New results are saved to the database first. Features are then built from the database, because most of them (recent form, standings, past results at this circuit) need history, not just the latest session.
- **Training** (dotted arrows): runs only now and then, for example once before the season. It learns from past data in the database and produces a new model version for the pipeline to use.

The website **never** talks to FastF1 or the database directly. If the outside data source goes down, the site keeps working from its own database (NFR-03).

## 2. The parts

| # | Part | What it does | Built with | Requirements |
|---|---|---|---|---|
| 1 | **Data pipeline** | After each session, pulls new results, cleans them and saves them to the database. Then runs the model and saves the predictions. | Python, FastF1, pandas | TR-02, TR-04, NFR-02 |
| 2 | **ML models** | Two models: **pre-qualifying** (no grid data) and **post-qualifying** (uses the starting grid). Each trained model is saved with a version number. | scikit-learn (first choice) | D1, D2, TR-04, NFR-04 |
| 3 | **Database** | Stores races, drivers, teams, results, predictions, model versions and user accounts. | PostgreSQL | TR-01, NFR-10 |
| 4 | **API** | The only way in or out of the database. Serves predictions and results, and handles sign-up and log-in. | FastAPI | TR-03, TR-06, NFR-06 |
| 5 | **Website** | The pages people see: home, predictions, standings, results, fan game, how it works, projects and about me. | React | TR-05, NFR-01, NFR-08 |
| 6 | **CI/CD and hosting** | Runs tests on every pull request, deploys `main` automatically, and hosts the live site. | GitHub Actions, AWS | TR-07, TR-08, NFR-07, NFR-09 |

## 3. What happens on a race weekend

| When | What runs | Result |
|---|---|---|
| Before qualifying | Pipeline runs the **pre-qualifying** model | Prediction for fans and fantasy players before the lineup lock (US-01, US-10) |
| Within 2 hours of qualifying ending | Pipeline loads the qualifying result and grid, then runs the **post-qualifying** model | Updated prediction (US-02, US-03, NFR-02) |
| Within 24 hours of the race | Pipeline loads the race result and updates standings | Results, standings and model accuracy updated (US-05 to US-07, US-13, NFR-02) |

The website only **reads** these stored results. Nothing is calculated when a visitor opens a page, which keeps pages fast (NFR-01).

## 4. Key decisions

| ID | Decision | Why |
|---|---|---|
| **A1** | The website goes through the API for everything | Keeps the database off the internet, and lets the front end and database change without breaking each other (TR-03) |
| **A2** | Predictions are made by the pipeline and stored, not made live when someone visits | Faster pages, and every prediction is saved with a time stamp, so it can't be changed after the race (TR-04) |
| **A3** | Use FastF1's results-only mode (`backend='ergast'`), which reads from Jolpica-F1 | The spike found F1's live-timing feed returns HTTP 401. Jolpica-F1 worked reliably and should avoid the slow retries (about 75 s per season) |
| **A4** | One **backfill** of past seasons, then small **incremental** loads after each session | Past seasons never change, so there is no need to download them again every week |
| **A5** | v1 features come from results data only (grid, form, standings, team, circuit) | Lap, tyre, pit-stop and weather data is not available for now. OpenF1 will be checked as a backup source later |
| **A6** | Build and test everything locally first; deploy to AWS in Sprint 6 | Keeps costs near zero while building (charter constraint, NFR-07) |

## 5. Hosting on AWS (to decide in Sprint 6)

The exact AWS services will be chosen at deployment time, based on cost (NFR-07: free credits first, then under about A$10/month). Options to compare then:

| Part | Options |
|---|---|
| Website | S3 + CloudFront (static hosting) |
| API | AWS App Runner, Lambda, or a small EC2 instance |
| Database | Amazon RDS for PostgreSQL, or a free external Postgres host if RDS costs too much |
| Pipeline schedule | GitHub Actions scheduled workflow, or EventBridge + Lambda |
| Secrets | GitHub Secrets and AWS Secrets Manager or environment variables (NFR-06) |

A billing alarm is set up on day one of using AWS (TR-07).

## 6. Planned folder structure

```
f1-race-predictor/
├── pipeline/     # data loading, cleaning, feature building, running predictions
├── models/       # training code and saved model versions
├── api/          # FastAPI backend
├── web/          # React front end
├── notebooks/    # exploration (not used in production)
├── tests/        # automated tests run by CI
├── docs/         # charter, requirements, architecture, spikes
└── .github/      # CI/CD workflows
```

## 7. Risks and open questions

- [ ] **Jolpica-F1 is run by volunteers.** If it goes down, the site still works from our database (A1, NFR-03), but new data stops. Check its rate limits when building the pipeline.
- [ ] **OpenF1 as a backup** for lap and pit-stop data. To check before the model is improved.
- [ ] **Where the pipeline runs on a schedule.** GitHub Actions is free and simple; decide in Sprint 6.
- [ ] **Sprint weekends.** Still open from requirements section 8.