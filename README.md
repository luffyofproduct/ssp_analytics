# ssp_analytics

A self-hosted [dbt](https://www.getdbt.com/) project that turns raw NBA game data into a small dimensional warehouse and one reporting table, on Postgres.

I built it in 2024 to practise the full analytics-engineering loop: sources, staging, a star schema, tests, documentation, and CI/CD with GitHub Actions.

## What it produces

`nba_games_detail` is the reporting table: one row per game played, with the date, both teams (name, head coach, general manager, division, conference), the score by quarter and overtime, the point differential, and who won.

## How the data flows

```
raw_nba (API, loaded by Airbyte)          raw_google_sheets (reference sheets, loaded by Airbyte)
  games_response, teams_response            franchise_active, franchise_coaches, franchise_general_managers
            │                                              │
            └──────────────── staging (views) ─────────────┘
                 stg_nba__games, stg_nba__teams,
                 stg_gsheets__franchise_actives / _head_coaches / _general_managers
                                   │
                          warehouse (tables)
                 dim_teams, dim_games, dim_calendar_dates, fct_games_played
                                   │
                            marts (tables)
                             nba_games_detail
```

| Layer | Materialized as | What it does |
|---|---|---|
| `staging` | views | Unpacks the raw JSON API responses, then renames and types the columns, one model per source table. |
| `warehouse` | tables | A star schema: three dimensions and one fact table, joined on surrogate keys from `dbt_utils.generate_surrogate_key`. |
| `marts` | tables | Joins the fact table back to its dimensions into one wide table for reporting. |

## Environments

The `generate_schema_name` macro decides where models are built:

- **Production** (`prod` target): each layer gets its own schema, `staging`, `warehouse` and `marts`.
- **Development and CI**: everything is built in the target's single schema, so a developer or a pull request never writes over production.

## Tests and documentation

- Every warehouse and mart model has `unique` and `not_null` tests on its key.
- The mart and the macro are documented in the `_*__docs.md` files next to them, which feed `dbt docs`.
- SQL follows the [style guide](_project_docs/style_guide.md).

## CI/CD

Three GitHub Actions workflows run dbt against the database, using credentials stored as repository secrets:

| Workflow | Runs on | What it does |
|---|---|---|
| `ci.yml` | every pull request to `main` | `dbt build` into the CI schema, so a change must build and pass its tests before merge. |
| `post_merge_deploy.yml` | a merged pull request | `dbt build` against production. |
| `daily_refresh.yml` | manual trigger (the daily schedule is switched off) | Rebuilds the warehouse and marts in production. |

## Run it yourself

You need Python 3.9+, a Postgres database with the raw tables loaded, and a dbt profile named `ssp_analytics`.

```sh
pip install -r requirements.txt
dbt deps
dbt build
```

`_project_docs/automation/profiles.yml` is the profile the workflows use. It reads `DBT_USER`, `DBT_PASSWORD`, `DATABASE_HOST` and `DATABASE_PORT` from the environment.

## Stack

dbt-core 1.7, dbt-postgres, dbt_utils, Airbyte, GitHub Actions.
