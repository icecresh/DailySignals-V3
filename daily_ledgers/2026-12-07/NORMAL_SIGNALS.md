# Daily Signals V3 — 2026-12-07

As of UTC: 2026-12-07T15:24:18.388984+00:00

**NORMAL SIGNALS: No production-approved signals.**

Historical matches: 22194
Upcoming mapped fixtures: 6
Evaluated cells: 78
Research-qualified candidates: 35

## Research candidates — NOT publication-approved

- Venezia vs Sassuolo | cards_o15 | research estimate 86.2% | hist_gradient_boosting, extra_trees, catboost
- Fiorentina vs Cagliari | cards_o15 | research estimate 86.2% | hist_gradient_boosting, extra_trees, catboost
- Hibernian vs Rangers | cards_o15 | research estimate 86.2% | hist_gradient_boosting, extra_trees, catboost
- Córdoba vs Las Palmas | cards_o25 | research estimate 92.3% | extra_trees, catboost, xgboost
- Alverca vs Moreirense | cards_o25 | research estimate 88.0% | extra_trees, catboost, xgboost
- Sevilla vs Málaga | cards_o25 | research estimate 81.3% | extra_trees, catboost, xgboost
- Venezia vs Sassuolo | corners_o65 | research estimate 87.0% | logistic, catboost, lightgbm
- Sevilla vs Málaga | corners_o65 | research estimate 85.2% | logistic, catboost, lightgbm
- Córdoba vs Las Palmas | corners_o65 | research estimate 85.2% | logistic, catboost, lightgbm
- Fiorentina vs Cagliari | corners_o65 | research estimate 85.2% | logistic, catboost, lightgbm
- Hibernian vs Rangers | corners_o65 | research estimate 85.2% | logistic, catboost, lightgbm
- Alverca vs Moreirense | corners_o65 | research estimate 81.2% | logistic, catboost, lightgbm
- Hibernian vs Rangers | dc_12 | research estimate 76.0% | catboost, logistic, xgboost
- Córdoba vs Las Palmas | dc_12 | research estimate 73.7% | catboost, logistic, xgboost
- Fiorentina vs Cagliari | dc_12 | research estimate 73.2% | catboost, logistic, xgboost
- Sevilla vs Málaga | dc_12 | research estimate 73.0% | catboost, logistic, xgboost
- Venezia vs Sassuolo | dc_12 | research estimate 73.0% | catboost, logistic, xgboost
- Alverca vs Moreirense | dc_12 | research estimate 71.9% | catboost, logistic, xgboost
- Alverca vs Moreirense | dc_1x | research estimate 81.3% | logistic, catboost, xgboost
- Córdoba vs Las Palmas | dc_1x | research estimate 77.6% | logistic, catboost, xgboost
- Sevilla vs Málaga | dc_1x | research estimate 76.4% | logistic, catboost, xgboost
- Venezia vs Sassuolo | dc_1x | research estimate 71.1% | logistic, catboost, xgboost
- Fiorentina vs Cagliari | dc_1x | research estimate 71.1% | logistic, catboost, xgboost
- Hibernian vs Rangers | dc_x2 | research estimate 80.4% | logistic, xgboost, lightgbm
- Córdoba vs Las Palmas | fh_o05 | research estimate 75.7% | logistic, xgboost, catboost
- Sevilla vs Málaga | fh_o05 | research estimate 75.0% | logistic, xgboost, catboost
- Hibernian vs Rangers | fh_o05 | research estimate 75.0% | logistic, xgboost, catboost
- Fiorentina vs Cagliari | fh_o05 | research estimate 71.2% | logistic, xgboost, catboost
- Venezia vs Sassuolo | fh_o05 | research estimate 70.9% | logistic, xgboost, catboost
- Córdoba vs Las Palmas | ft_o15 | research estimate 81.6% | logistic, catboost, xgboost
- Hibernian vs Rangers | ft_o15 | research estimate 81.6% | logistic, catboost, xgboost
- Sevilla vs Málaga | ft_o15 | research estimate 77.4% | logistic, catboost, xgboost
- Fiorentina vs Cagliari | ft_o15 | research estimate 77.4% | logistic, catboost, xgboost
- Venezia vs Sassuolo | ft_o15 | research estimate 74.9% | logistic, catboost, xgboost
- Alverca vs Moreirense | ft_o15 | research estimate 72.8% | logistic, catboost, xgboost

## Holdout research validation

- fh_o05: holdout N=4092, Brier=0.20177, selected=logistic, xgboost, catboost
- ft_o15: holdout N=4092, Brier=0.17108, selected=logistic, catboost, xgboost
- ft_o25: holdout N=4092, Brier=0.24602, selected=catboost, xgboost, extra_trees
- btts: holdout N=4092, Brier=0.24615, selected=catboost, logistic, extra_trees
- home_win: holdout N=4092, Brier=0.23045, selected=logistic, xgboost, lightgbm
- draw: holdout N=4092, Brier=0.18938, selected=catboost, logistic, xgboost
- away_win: holdout N=4092, Brier=0.19828, selected=logistic, catboost, xgboost
- dc_1x: holdout N=4092, Brier=0.19823, selected=logistic, catboost, xgboost
- dc_x2: holdout N=4092, Brier=0.23055, selected=logistic, xgboost, lightgbm
- dc_12: holdout N=4092, Brier=0.18949, selected=catboost, logistic, xgboost
- corners_o65: holdout N=4092, Brier=0.12993, selected=logistic, catboost, lightgbm
- cards_o15: holdout N=4092, Brier=0.09836, selected=hist_gradient_boosting, extra_trees, catboost
- cards_o25: holdout N=4092, Brier=0.18983, selected=extra_trees, catboost, xgboost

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
Fixture exclusion counts: {"NOT_PREMATCH": 1, "NO_SCHEDULED_EVENTS": 13, "UNMAPPED_TEAM": 1}
- [INFO] {"league": "E0", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "E1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "E2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "E3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "D1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "D2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [EXCLUSION] {"league": "SP2", "event_id": "401882293", "error": "NOT_PREMATCH"}
- [INFO] {"league": "I2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "F1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [EXCLUSION] {"league": "F2", "fixture": "Rodez Aveyron vs Stade de Reims", "error": "UNMAPPED_TEAM", "unmapped_home": "Rodez Aveyron", "unmapped_away": "Stade de Reims"}
- [INFO] {"league": "N1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "B1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
