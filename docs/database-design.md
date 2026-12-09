# Database design — F1 Race Predictor

**Version:** 0.1 (draft)  **Issue:** #13  **Owner:** Nithin JS  **Related:** [Requirements](requirements.md) · [Architecture](architecture.md) · [FastF1 spike findings](spikes/fastf1-findings.md)

> This document describes the PostgreSQL tables (TR-01): what each one stores, how they link, and the rules that keep the data correct.

---

## 1. Table diagram (ERD)

```mermaid
erDiagram
    CIRCUIT ||--o{ RACE : "hosts"
    RACE ||--o{ RESULT : "has"
    DRIVER ||--o{ RESULT : "gets"
    TEAM ||--o{ RESULT : "enters"
    RACE ||--o{ PREDICTION : "is predicted in"
    DRIVER ||--o{ PREDICTION : "is predicted in"
    MODEL_VERSION ||--o{ PREDICTION : "makes"
    TEAM ||--o{ PREDICTION : "is predicted in"
    APP_USER ||--o{ FAN_PREDICTION : "submits"
    RACE ||--o{ FAN_PREDICTION : "is predicted in"
    FAN_PREDICTION ||--|{ FAN_PREDICTION_ENTRY : "contains"
    DRIVER ||--o{ FAN_PREDICTION_ENTRY : "is placed in"

    CIRCUIT {
        int circuit_id PK
        string source_id UK
        string name
        string locality
        string country
    }
    RACE {
        int race_id PK
        int circuit_id FK
        int season
        int round
        string name
        timestamp qualifying_start
        timestamp race_start
    }
    DRIVER {
        int driver_id PK
        string source_id UK
        string code
        string first_name
        string last_name
        string nationality
    }
    TEAM {
        int team_id PK
        string source_id UK
        string name
        string nationality
    }
    RESULT {
        int result_id PK
        int race_id FK
        int driver_id FK
        int team_id FK
        int qualifying_position
        int grid_position
        int finish_position
        string status
        float points
    }
    MODEL_VERSION {
        int model_version_id PK
        string model_type
        string version
        timestamp trained_at
        string training_seasons
        string file_path
    }
    PREDICTION {
        int prediction_id PK
        int race_id FK
        int driver_id FK
        int model_version_id FK
        int team_id FK
        int predicted_position
        float top10_probability
        timestamp created_at
    }
    APP_USER {
        int user_id PK
        string display_name
        string email UK
        string password_hash
        timestamp created_at
    }
    FAN_PREDICTION {
        int fan_prediction_id PK
        int user_id FK
        int race_id FK
        timestamp submitted_at
    }
    FAN_PREDICTION_ENTRY {
        int fan_prediction_id PK, FK
        int driver_id PK, FK
        int predicted_position
    }
```

**How to read the lines:** `||--o{` means "one to many". For example, one circuit hosts many races, but each race is at one circuit. `||--|{` means "one to at least one": a fan prediction must contain at least one entry.

## 2. The tables

| Table | One row = | Main stories |
|---|---|---|
| **circuit** | one track | D4, US-07 |
| **race** | one race weekend | US-01, US-07, US-20 |
| **driver** | one driver | most stories |
| **team** | one constructor | US-06, US-12 |
| **result** | one driver's result in one race | US-03, US-05 to US-07, US-13 |
| **model_version** | one trained model (pre- or post-qualifying) | TR-04, US-13 |
| **prediction** | one driver's predicted position, from one model, for one race | US-01, US-02, US-10, US-11 |
| **app_user** | one fan account | US-21 |
| **fan_prediction** | one fan's prediction for one race | US-08, US-09, US-22 |
| **fan_prediction_entry** | one driver's place within a fan's prediction | US-08, US-09 |

## 3. Design decisions

| ID | Decision | Why |
|---|---|---|
| **DB1** | `team_id` is stored on **result**, not on driver | Drivers change teams (e.g. Hamilton: Mercedes in 2024, Ferrari in 2025). Storing the team per race keeps history correct, which "recent team form" features depend on. |
| **DB2** | **Standings are calculated** from results, not stored | They are just points added up. Storing them separately risks the two disagreeing (one source of truth). |
| **DB3** | Race stores `circuit_id`, not the circuit name | Each fact is stored once and linked by keys (normalisation). |
| **DB4** | `qualifying_position` and `grid_position` are separate | Grid penalties can move a driver back. `grid_position = 0` means a pit-lane start (spike finding). |
| **DB5** | `finish_position` plus `status` | `status` tells a normal finish apart from a DNF and its reason. It is the source for DNF features (US-15). |
| **DB6** | Every prediction stores its `model_version_id` and `created_at` | Shows which model made each prediction and proves it was made before the session (NFR-04). Predictions are never edited after the race. |
| **DB7** | `source_id` columns hold Jolpica-F1's own IDs (e.g. `hamilton`, `albert_park`) | Lets the pipeline match incoming data to existing rows, so loading the same race twice updates rather than duplicates. |
| **DB8** | A fan prediction is split into a header (`fan_prediction`) and entries (`fan_prediction_entry`) | A predicted order is a list of about 20 drivers. One row per driver keeps it in proper table form and easy to score. |
| **DB9** | The user table is named `app_user` | `user` is a reserved word in PostgreSQL. |
| **DB10** | `password_hash` only, never the password | NFR-06. Only email, display name and the hash are stored (NFR-10). |
| **DB11** | `team_id` is also stored on **prediction** | Before a race there is no result row yet, so the prediction must record which team each driver is driving for. Needed for predicted constructors' results (US-12). |
| **DB12** | A result row is created **after qualifying**, then completed after the race | `qualifying_position` and `grid_position` are filled first, so the starting grid can be shown before the race (US-03). `finish_position`, `status` and `points` stay empty until the race result is loaded. |
| **DB13** | Contact form messages (US-23) are **not** stored in the database | They are sent straight to the developer's inbox, so no extra personal data is kept (NFR-10). |

## 4. Rules the database enforces

| Table | Rule | Why |
|---|---|---|
| result | Unique (`race_id`, `driver_id`) | One result per driver per race. Stops duplicate loads. |
| race | Unique (`season`, `round`) | One race per round. |
| prediction | Unique (`race_id`, `driver_id`, `model_version_id`) | One prediction per driver per model per race. |
| fan_prediction | Unique (`user_id`, `race_id`) | One prediction per fan per race. |
| fan_prediction_entry | Primary key (`fan_prediction_id`, `driver_id`) | Each driver appears once in a fan's prediction. |
| app_user | Unique `email` | One account per email. |
| model_version | `model_type` is `pre_qualifying` or `post_qualifying` | Matches the two models (D2). |
| fan_prediction, fan_prediction_entry | Deleted automatically when their user (or parent fan prediction) is deleted | Users can delete their account (NFR-10). |
| model_version | Unique (`model_type`, `version`) | No two models share a version number. |

## 5. Open questions

- [ ] **Sprint races:** if sprint weekends are added later, results may need a `session_type` column (still open in requirements section 8).
- [ ] **Model metrics:** store each model's test scores in `model_version`, or calculate them from predictions and results? Decide when building the model.
- [ ] **DNF probability (US-15, Could):** add a `dnf_probability` column to `prediction` if and when it is built.