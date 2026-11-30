# Daily Signals V3 — 2026-11-30

As of UTC: 2026-11-30T15:32:03.720750+00:00

**NORMAL SIGNALS: No production-approved signals.**

Historical matches: 22145
Upcoming mapped fixtures: 2
Evaluated cells: 26
Research-qualified candidates: 11

## Research candidates — NOT publication-approved

- Lecce vs Atalanta | cards_o15 | research estimate 86.1% | extra_trees, catboost, hist_gradient_boosting
- Cagliari vs AC Milan | cards_o15 | research estimate 86.1% | extra_trees, catboost, hist_gradient_boosting
- Lecce vs Atalanta | corners_o65 | research estimate 85.3% | logistic, catboost, lightgbm
- Cagliari vs AC Milan | corners_o65 | research estimate 81.4% | logistic, catboost, lightgbm
- Lecce vs Atalanta | dc_12 | research estimate 75.0% | catboost, logistic, xgboost
- Cagliari vs AC Milan | dc_12 | research estimate 74.2% | catboost, logistic, xgboost
- Cagliari vs AC Milan | dc_x2 | research estimate 75.1% | logistic, xgboost, catboost
- Lecce vs Atalanta | fh_o05 | research estimate 74.6% | logistic, xgboost, catboost
- Cagliari vs AC Milan | fh_o05 | research estimate 71.4% | logistic, xgboost, catboost
- Lecce vs Atalanta | ft_o15 | research estimate 80.2% | logistic, catboost, xgboost
- Cagliari vs AC Milan | ft_o15 | research estimate 78.2% | logistic, catboost, xgboost

## Holdout research validation

- fh_o05: holdout N=4076, Brier=0.20152, selected=logistic, xgboost, catboost
- ft_o15: holdout N=4076, Brier=0.17196, selected=logistic, catboost, xgboost
- ft_o25: holdout N=4076, Brier=0.24591, selected=catboost, xgboost, logistic
- btts: holdout N=4076, Brier=0.24634, selected=catboost, logistic, extra_trees
- home_win: holdout N=4076, Brier=0.23007, selected=logistic, xgboost, catboost
- draw: holdout N=4076, Brier=0.18925, selected=catboost, logistic, xgboost
- away_win: holdout N=4076, Brier=0.19888, selected=logistic, catboost, xgboost
- dc_1x: holdout N=4076, Brier=0.19883, selected=logistic, catboost, xgboost
- dc_x2: holdout N=4076, Brier=0.22996, selected=logistic, xgboost, catboost
- dc_12: holdout N=4076, Brier=0.18924, selected=catboost, logistic, xgboost
- corners_o65: holdout N=4076, Brier=0.12949, selected=logistic, catboost, lightgbm
- cards_o15: holdout N=4076, Brier=0.09815, selected=extra_trees, catboost, hist_gradient_boosting
- cards_o25: holdout N=4076, Brier=0.18957, selected=extra_trees, catboost, xgboost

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
Fixture exclusion counts: {"NO_SCHEDULED_EVENTS": 14, "UNMAPPED_TEAM": 5}
- [INFO] {"league": "E0", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "E1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "E2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "E3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "D1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "D2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [EXCLUSION] {"league": "SP1", "fixture": "Espanyol vs Getafe", "error": "UNMAPPED_TEAM", "unmapped_home": "Espanyol", "unmapped_away": null}
- [EXCLUSION] {"league": "SP2", "fixture": "Real Oviedo vs RC Celta Fortuna", "error": "UNMAPPED_TEAM", "unmapped_home": "Real Oviedo", "unmapped_away": "RC Celta Fortuna"}
- [EXCLUSION] {"league": "I2", "fixture": "Catanzaro vs US Avellino", "error": "UNMAPPED_TEAM", "unmapped_home": null, "unmapped_away": "US Avellino"}
- [INFO] {"league": "F1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "F2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "N1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "B1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [EXCLUSION] {"league": "P1", "fixture": "Benfica vs FC Famalicao", "error": "UNMAPPED_TEAM", "unmapped_home": null, "unmapped_away": "FC Famalicao"}
- [EXCLUSION] {"league": "P1", "fixture": "Casa Pia vs Braga", "error": "UNMAPPED_TEAM", "unmapped_home": null, "unmapped_away": "Braga"}
- [INFO] {"league": "SC0", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
