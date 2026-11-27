# Daily Signals V3 — 2026-11-27

As of UTC: 2026-11-27T13:55:30.565923+00:00

**NORMAL SIGNALS: No production-approved signals.**

Historical matches: 22005
Upcoming mapped fixtures: 8
Evaluated cells: 104
Research-qualified candidates: 42

## Research candidates — NOT publication-approved

- Nottingham Forest vs Chelsea | cards_o15 | research estimate 91.5% | extra_trees, hist_gradient_boosting, catboost
- Southampton vs Middlesbrough | cards_o15 | research estimate 89.0% | extra_trees, hist_gradient_boosting, catboost
- Brest vs Paris FC | cards_o15 | research estimate 87.8% | extra_trees, hist_gradient_boosting, catboost
- Werder Bremen vs Borussia Mönchengladbach | cards_o15 | research estimate 86.7% | extra_trees, hist_gradient_boosting, catboost
- Venezia vs Bologna | cards_o15 | research estimate 86.4% | extra_trees, hist_gradient_boosting, catboost
- Maritimo vs C.D. Nacional | cards_o25 | research estimate 82.0% | extra_trees, catboost, xgboost
- Levante vs Racing Santander | cards_o25 | research estimate 79.8% | extra_trees, catboost, xgboost
- FC Groningen vs Willem II | corners_o65 | research estimate 89.2% | logistic, catboost, xgboost
- Southampton vs Middlesbrough | corners_o65 | research estimate 87.3% | logistic, catboost, xgboost
- Werder Bremen vs Borussia Mönchengladbach | corners_o65 | research estimate 87.3% | logistic, catboost, xgboost
- Nottingham Forest vs Chelsea | corners_o65 | research estimate 84.4% | logistic, catboost, xgboost
- Levante vs Racing Santander | corners_o65 | research estimate 84.4% | logistic, catboost, xgboost
- Venezia vs Bologna | corners_o65 | research estimate 84.4% | logistic, catboost, xgboost
- Brest vs Paris FC | corners_o65 | research estimate 80.9% | logistic, catboost, xgboost
- Maritimo vs C.D. Nacional | corners_o65 | research estimate 80.9% | logistic, catboost, xgboost
- Southampton vs Middlesbrough | dc_12 | research estimate 78.4% | catboost, logistic, xgboost
- FC Groningen vs Willem II | dc_12 | research estimate 74.2% | catboost, logistic, xgboost
- Nottingham Forest vs Chelsea | dc_12 | research estimate 72.4% | catboost, logistic, xgboost
- Werder Bremen vs Borussia Mönchengladbach | dc_12 | research estimate 72.4% | catboost, logistic, xgboost
- Levante vs Racing Santander | dc_12 | research estimate 72.4% | catboost, logistic, xgboost
- Venezia vs Bologna | dc_12 | research estimate 72.4% | catboost, logistic, xgboost
- Brest vs Paris FC | dc_12 | research estimate 72.4% | catboost, logistic, xgboost
- Maritimo vs C.D. Nacional | dc_12 | research estimate 71.9% | catboost, logistic, xgboost
- Werder Bremen vs Borussia Mönchengladbach | dc_1x | research estimate 76.3% | logistic, xgboost, catboost
- FC Groningen vs Willem II | dc_1x | research estimate 75.9% | logistic, xgboost, catboost
- Levante vs Racing Santander | dc_1x | research estimate 70.6% | logistic, xgboost, catboost
- Venezia vs Bologna | dc_x2 | research estimate 72.0% | logistic, lightgbm, xgboost
- Maritimo vs C.D. Nacional | dc_x2 | research estimate 72.0% | logistic, lightgbm, xgboost
- FC Groningen vs Willem II | fh_o05 | research estimate 93.3% | extra_trees, logistic, catboost
- Werder Bremen vs Borussia Mönchengladbach | fh_o05 | research estimate 77.1% | extra_trees, logistic, catboost
- Southampton vs Middlesbrough | fh_o05 | research estimate 76.5% | extra_trees, logistic, catboost
- Levante vs Racing Santander | fh_o05 | research estimate 72.1% | extra_trees, logistic, catboost
- Brest vs Paris FC | fh_o05 | research estimate 72.1% | extra_trees, logistic, catboost
- FC Groningen vs Willem II | ft_o15 | research estimate 91.2% | logistic, catboost, xgboost
- Southampton vs Middlesbrough | ft_o15 | research estimate 80.8% | logistic, catboost, xgboost
- Werder Bremen vs Borussia Mönchengladbach | ft_o15 | research estimate 80.8% | logistic, catboost, xgboost
- Levante vs Racing Santander | ft_o15 | research estimate 76.3% | logistic, catboost, xgboost
- Brest vs Paris FC | ft_o15 | research estimate 76.3% | logistic, catboost, xgboost
- Venezia vs Bologna | ft_o15 | research estimate 74.2% | logistic, catboost, xgboost
- Nottingham Forest vs Chelsea | ft_o15 | research estimate 72.9% | logistic, catboost, xgboost
- Maritimo vs C.D. Nacional | ft_o15 | research estimate 72.1% | logistic, catboost, xgboost
- FC Groningen vs Willem II | ft_o25 | research estimate 71.1% | catboost, logistic, xgboost

## Holdout research validation

- fh_o05: holdout N=4081, Brier=0.20127, selected=extra_trees, logistic, catboost
- ft_o15: holdout N=4081, Brier=0.17216, selected=logistic, catboost, xgboost
- ft_o25: holdout N=4081, Brier=0.2456, selected=catboost, logistic, xgboost
- btts: holdout N=4081, Brier=0.24631, selected=catboost, logistic, extra_trees
- home_win: holdout N=4081, Brier=0.23123, selected=logistic, lightgbm, xgboost
- draw: holdout N=4081, Brier=0.18986, selected=catboost, logistic, xgboost
- away_win: holdout N=4081, Brier=0.19697, selected=logistic, xgboost, catboost
- dc_1x: holdout N=4081, Brier=0.19693, selected=logistic, xgboost, catboost
- dc_x2: holdout N=4081, Brier=0.23115, selected=logistic, lightgbm, xgboost
- dc_12: holdout N=4081, Brier=0.18988, selected=catboost, logistic, xgboost
- corners_o65: holdout N=4081, Brier=0.12968, selected=logistic, catboost, xgboost
- cards_o15: holdout N=4081, Brier=0.09945, selected=extra_trees, hist_gradient_boosting, catboost
- cards_o25: holdout N=4081, Brier=0.19104, selected=extra_trees, catboost, xgboost

## Independent production audit

Production approval: BLOCKED
Blocking reasons: 15

- FIXTURE_INTEGRITY_ISSUES
- INSUFFICIENT_PROSPECTIVE_OUTCOMES
- MISSING_HIGH_CONFIDENCE_CALIBRATION_away_win
- MISSING_HIGH_CONFIDENCE_CALIBRATION_btts
- MISSING_HIGH_CONFIDENCE_CALIBRATION_cards_o15
- MISSING_HIGH_CONFIDENCE_CALIBRATION_cards_o25
- MISSING_HIGH_CONFIDENCE_CALIBRATION_corners_o65
- MISSING_HIGH_CONFIDENCE_CALIBRATION_dc_12
- MISSING_HIGH_CONFIDENCE_CALIBRATION_dc_1x
- MISSING_HIGH_CONFIDENCE_CALIBRATION_dc_x2
- MISSING_HIGH_CONFIDENCE_CALIBRATION_draw
- MISSING_HIGH_CONFIDENCE_CALIBRATION_fh_o05
- MISSING_HIGH_CONFIDENCE_CALIBRATION_ft_o15
- MISSING_HIGH_CONFIDENCE_CALIBRATION_ft_o25
- MISSING_HIGH_CONFIDENCE_CALIBRATION_home_win

## Exclusions and warnings

Competition coverage is limited to configured leagues with available historical and fixture sources; not all global football.
Card events are yellow cards only, pending verified settlement rules.
Unmapped fixture names and missing source data are excluded.
Research-qualified is NOT equivalent to publication-authorized.

Configured competitions: 19
Fixture exclusion counts: {"NO_SCHEDULED_EVENTS": 8, "UNMAPPED_TEAM": 4}
- [INFO] {"league": "E2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "E3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [EXCLUSION] {"league": "D2", "fixture": "1. FC Heidenheim 1846 vs 1. FC Nürnberg", "error": "UNMAPPED_TEAM", "unmapped_home": "1. FC Heidenheim 1846", "unmapped_away": "1. FC Nürnberg"}
- [EXCLUSION] {"league": "D2", "fixture": "VfL Bochum vs SV Darmstadt 98", "error": "UNMAPPED_TEAM", "unmapped_home": null, "unmapped_away": "SV Darmstadt 98"}
- [EXCLUSION] {"league": "SP2", "fixture": "Leganés vs CD Sabadell", "error": "UNMAPPED_TEAM", "unmapped_home": null, "unmapped_away": "CD Sabadell"}
- [INFO] {"league": "I2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "F2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [EXCLUSION] {"league": "B1", "fixture": "OH Leuven vs KV Kortrijk", "error": "UNMAPPED_TEAM", "unmapped_home": null, "unmapped_away": "KV Kortrijk"}
- [INFO] {"league": "SC0", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
