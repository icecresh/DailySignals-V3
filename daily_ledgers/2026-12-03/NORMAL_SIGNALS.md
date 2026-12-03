# Daily Signals V3 — 2026-12-03

As of UTC: 2026-12-03T03:53:58.250143+00:00

**NORMAL SIGNALS: No production-approved signals.**

Historical matches: 22152
Upcoming mapped fixtures: 1
Evaluated cells: 13
Research-qualified candidates: 6

## Research candidates — NOT publication-approved

- Tottenham Hotspur vs Fulham | cards_o15 | research estimate 88.0% | extra_trees, catboost, hist_gradient_boosting
- Tottenham Hotspur vs Fulham | corners_o65 | research estimate 85.3% | logistic, catboost, lightgbm
- Tottenham Hotspur vs Fulham | dc_12 | research estimate 76.5% | catboost, logistic, xgboost
- Tottenham Hotspur vs Fulham | dc_1x | research estimate 77.1% | logistic, catboost, xgboost
- Tottenham Hotspur vs Fulham | fh_o05 | research estimate 71.4% | logistic, xgboost, catboost
- Tottenham Hotspur vs Fulham | ft_o15 | research estimate 74.1% | logistic, catboost, xgboost

## Holdout research validation

- fh_o05: holdout N=4083, Brier=0.20141, selected=logistic, xgboost, catboost
- ft_o15: holdout N=4083, Brier=0.172, selected=logistic, catboost, xgboost
- ft_o25: holdout N=4083, Brier=0.24586, selected=catboost, xgboost, logistic
- btts: holdout N=4083, Brier=0.24634, selected=catboost, logistic, extra_trees
- home_win: holdout N=4083, Brier=0.22995, selected=logistic, xgboost, catboost
- draw: holdout N=4083, Brier=0.18932, selected=catboost, logistic, xgboost
- away_win: holdout N=4083, Brier=0.19881, selected=logistic, catboost, xgboost
- dc_1x: holdout N=4083, Brier=0.19876, selected=logistic, catboost, xgboost
- dc_x2: holdout N=4083, Brier=0.22984, selected=logistic, xgboost, catboost
- dc_12: holdout N=4083, Brier=0.18932, selected=catboost, logistic, xgboost
- corners_o65: holdout N=4083, Brier=0.12932, selected=logistic, catboost, lightgbm
- cards_o15: holdout N=4083, Brier=0.098, selected=extra_trees, catboost, hist_gradient_boosting
- cards_o25: holdout N=4083, Brier=0.18944, selected=extra_trees, catboost, xgboost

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
Fixture exclusion counts: {"NO_SCHEDULED_EVENTS": 18}
- [INFO] {"league": "E1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "E2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "E3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "D1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "D2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SP1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SP2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "I1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "I2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "F1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "F2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "N1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "B1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "P1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC0", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
