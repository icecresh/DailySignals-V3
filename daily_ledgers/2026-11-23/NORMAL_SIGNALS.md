# Daily Signals V3 — 2026-11-23

As of UTC: 2026-11-23T14:43:12.960146+00:00

**NORMAL SIGNALS: No production-approved signals.**

Historical matches: 21815
Upcoming mapped fixtures: 6
Evaluated cells: 78
Research-qualified candidates: 29

## Research candidates — NOT publication-approved

- Sochaux vs Dunkerque | cards_o15 | research estimate 93.5% | extra_trees, hist_gradient_boosting, catboost
- Monza vs Fiorentina | cards_o15 | research estimate 88.0% | extra_trees, hist_gradient_boosting, catboost
- Ceuta vs Almería | cards_o25 | research estimate 89.7% | extra_trees, catboost, xgboost
- Brentford vs Everton | cards_o25 | research estimate 81.0% | extra_trees, catboost, xgboost
- Levante vs Elche | cards_o25 | research estimate 80.5% | extra_trees, catboost, xgboost
- Nantes vs Grenoble | cards_o25 | research estimate 80.5% | extra_trees, catboost, xgboost
- Monza vs Fiorentina | corners_o65 | research estimate 88.2% | logistic, catboost, xgboost
- Levante vs Elche | corners_o65 | research estimate 84.4% | logistic, catboost, xgboost
- Ceuta vs Almería | corners_o65 | research estimate 84.4% | logistic, catboost, xgboost
- Nantes vs Grenoble | corners_o65 | research estimate 82.3% | logistic, catboost, xgboost
- Brentford vs Everton | corners_o65 | research estimate 81.3% | logistic, catboost, xgboost
- Sochaux vs Dunkerque | corners_o65 | research estimate 81.3% | logistic, catboost, xgboost
- Brentford vs Everton | dc_12 | research estimate 72.7% | catboost, logistic, xgboost
- Ceuta vs Almería | dc_12 | research estimate 72.7% | catboost, logistic, xgboost
- Monza vs Fiorentina | dc_12 | research estimate 72.7% | catboost, logistic, xgboost
- Nantes vs Grenoble | dc_12 | research estimate 72.7% | catboost, logistic, xgboost
- Levante vs Elche | dc_12 | research estimate 71.7% | catboost, logistic, xgboost
- Sochaux vs Dunkerque | dc_12 | research estimate 71.7% | catboost, logistic, xgboost
- Nantes vs Grenoble | dc_1x | research estimate 75.1% | logistic, catboost, xgboost
- Brentford vs Everton | dc_1x | research estimate 70.7% | logistic, catboost, xgboost
- Levante vs Elche | dc_1x | research estimate 70.7% | logistic, catboost, xgboost
- Ceuta vs Almería | dc_x2 | research estimate 71.4% | logistic, catboost, lightgbm
- Monza vs Fiorentina | fh_o05 | research estimate 76.1% | extra_trees, xgboost, logistic
- Monza vs Fiorentina | ft_o15 | research estimate 77.4% | logistic, catboost, extra_trees
- Nantes vs Grenoble | ft_o15 | research estimate 74.7% | logistic, catboost, extra_trees
- Brentford vs Everton | ft_o15 | research estimate 72.6% | logistic, catboost, extra_trees
- Levante vs Elche | ft_o15 | research estimate 72.6% | logistic, catboost, extra_trees
- Ceuta vs Almería | ft_o15 | research estimate 72.6% | logistic, catboost, extra_trees
- Sochaux vs Dunkerque | ft_o15 | research estimate 72.6% | logistic, catboost, extra_trees

## Holdout research validation

- fh_o05: holdout N=3979, Brier=0.20217, selected=extra_trees, xgboost, logistic
- ft_o15: holdout N=3979, Brier=0.17268, selected=logistic, catboost, extra_trees
- ft_o25: holdout N=3979, Brier=0.2451, selected=catboost, logistic, extra_trees
- btts: holdout N=3979, Brier=0.24667, selected=catboost, logistic, xgboost
- home_win: holdout N=3979, Brier=0.23195, selected=logistic, catboost, lightgbm
- draw: holdout N=3979, Brier=0.19109, selected=catboost, logistic, xgboost
- away_win: holdout N=3979, Brier=0.19667, selected=logistic, xgboost, catboost
- dc_1x: holdout N=3979, Brier=0.19694, selected=logistic, catboost, xgboost
- dc_x2: holdout N=3979, Brier=0.23203, selected=logistic, catboost, lightgbm
- dc_12: holdout N=3979, Brier=0.19108, selected=catboost, logistic, xgboost
- corners_o65: holdout N=3979, Brier=0.12999, selected=logistic, catboost, xgboost
- cards_o15: holdout N=3979, Brier=0.09824, selected=extra_trees, hist_gradient_boosting, catboost
- cards_o25: holdout N=3979, Brier=0.19115, selected=extra_trees, catboost, xgboost

## Independent production audit

Production approval: BLOCKED
Blocking reasons: 14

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
Fixture exclusion counts: {"NO_SCHEDULED_EVENTS": 14}
- [INFO] {"league": "E1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "E2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "E3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "D1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "D2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "I2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "F1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "N1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "B1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "P1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC0", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
