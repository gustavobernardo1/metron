# Public-data soybean yield pilot

Status: design proposal; not preregistered. No datasets downloaded, models trained, or benchmark results produced.

## Research question

For municipalities in Goiás, Brazil, how accurately can transparent statistical baselines and machine-learning models estimate annual soybean yield using historical yield and weather information available by a defined prediction date? Start with a municipal-scale, public-data pilot; do not interpret it as a field-scale validation of process-based crop models.

## Candidate data and feasibility gates

| Source | Intended role | Required audit before use |
| --- | --- | --- |
| [IBGE PAM / SIDRA table 1612](https://sidra.ibge.gov.br/tabela/1612) | Annual municipal soybean observations | Confirm variable IDs, yield units, crop codes, reporting period, missing/suppressed values, municipality codes and revision policy. |
| [CHIRPS](https://www.chc.ucsb.edu/data/chirps3) | Precipitation features | Pin product version; assess spatial aggregation, temporal coverage and availability at issuance. |
| [NASA POWER daily API](https://power.larc.nasa.gov/docs/services/api/temporal/daily/) | Candidate temperature and radiation covariates | Verify variable definitions, grid resolution, units, available dates, license and retrieval metadata. |
| [APSIM soybean documentation](https://docs.apsim.info/validation/Soybean) | Future mechanistic track | Audit version, required site inputs, cultivar, soil, management, licensing, calibration and matching observed yields. |
| [DSSAT CROPGRO Soybean](https://dssat.net/csm-cropgro-soybean/) | Future mechanistic track | Same audit; no direct ranking against municipal statistics without defensible aggregation and comparable reference data. |

Public access does not imply unrestricted redistribution. Record terms and retrieval date, retain queries and checksums, and prefer a reproducible downloader over committing raw data. Do not use UFG research or farm-level observations without documented authorization.

## Data contract

One row per municipality and reporting year; stable municipality identifier, year, crop identifier, observed yield (kg/ha after verified conversion), explicit missingness flags, provenance, weather aggregation window and feature availability date. Keep immutable target and feature tables separate; use keys and join diagnostics. Do not replace suppressed or unavailable outcomes with zero. Confirm what harvest and reporting year represent before selecting crop-weather seasons.

## Evaluation design

1. Audit coverage and construct a deterministic eligible observation cohort. Report exclusion counts, missingness and temporal/geographic coverage.
2. Define a retrospective track, and only establish a forecasting track after auditing the availability of weather and historical yield at the actual issue date. Do not compare the tracks as if they have identical information.
3. Reserve the latest eligible reporting years chronologically as a holdout; determine exact years after audit and freeze without consulting model performance. Use earlier years for rolling-origin model selection and training-only transformation. Separately evaluate leave-location/group-out generalization if adequate coverage permits.
4. Compare training-only regional mean, municipality history (with explicit cold-start fallback), a trend/regression baseline, and then Random Forest or gradient boosting under consistent input and tuning budgets. Never use holdout outcomes or later-released covariates in feature engineering.
5. Score paired predictions on the common eligible test cohort: MAE, RMSE, signed bias (prediction minus observation), coverage/failure rates, and dependence-aware uncertainty. Report municipal-scale results and clearly distinguish any area-weighted summary. Record runtimes and limitations separately.
6. Freeze cohort, source versions, prediction windows, split manifest, model configurations, seeds, metrics and commands before final evaluation.

## First milestone (no results yet)

- [ ] Verify the exact SIDRA soybean and yield identifiers and public-data terms.
- [ ] Implement a reproducible public-data acquisition and schema audit; test on a small sample.
- [ ] Confirm seasonal alignment and feature availability; document any unresolved mismatch.
- [ ] Specify and freeze a baseline experiment and holdout split.
- [ ] Run and test the baseline pipeline; save actual metrics and provenance.
- [ ] Publish a concise reproducible report only after review.

## Deliverable

A documented baseline benchmark with auditable data provenance, reproducible commands, held-out evaluation and transparent limitations. Keep domain-specific code here; expand to process-based models only when the inputs, observations and comparison unit justify it.
