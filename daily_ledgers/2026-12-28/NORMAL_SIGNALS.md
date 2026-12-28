# Daily Signals V3 — 2026-12-28

As of UTC: 2026-12-28T13:10:33.227781+00:00

**NORMAL SIGNALS: No production-approved signals.**

Historical matches: 22694
Upcoming mapped fixtures: 1
Evaluated cells: 13
Research-qualified candidates: 5

## Research candidates — NOT publication-approved

- Gil Vicente vs Arouca | cards_o25 | research estimate 85.7% | extra_trees, catboost, xgboost
- Gil Vicente vs Arouca | corners_o65 | research estimate 78.9% | logistic, catboost, xgboost
- Gil Vicente vs Arouca | dc_12 | research estimate 71.8% | catboost, extra_trees, logistic
- Gil Vicente vs Arouca | dc_1x | research estimate 71.6% | logistic, xgboost, catboost
- Gil Vicente vs Arouca | ft_o15 | research estimate 71.7% | logistic, catboost, extra_trees

## Holdout research validation

- fh_o05: holdout N=4173, Brier=0.1997, selected=logistic, catboost, extra_trees
- ft_o15: holdout N=4173, Brier=0.1687, selected=logistic, catboost, extra_trees
- ft_o25: holdout N=4173, Brier=0.24378, selected=logistic, catboost, xgboost
- btts: holdout N=4173, Brier=0.24594, selected=catboost, logistic, xgboost
- home_win: holdout N=4173, Brier=0.22955, selected=logistic, xgboost, catboost
- draw: holdout N=4173, Brier=0.19116, selected=catboost, extra_trees, logistic
- away_win: holdout N=4173, Brier=0.1979, selected=logistic, xgboost, catboost
- dc_1x: holdout N=4173, Brier=0.19788, selected=logistic, xgboost, catboost
- dc_x2: holdout N=4173, Brier=0.22966, selected=logistic, xgboost, catboost
- dc_12: holdout N=4173, Brier=0.19104, selected=catboost, extra_trees, logistic
- corners_o65: holdout N=4173, Brier=0.12798, selected=logistic, catboost, xgboost
- cards_o15: holdout N=4173, Brier=0.09712, selected=extra_trees, catboost, xgboost
- cards_o25: holdout N=4173, Brier=0.18875, selected=extra_trees, catboost, xgboost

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
Fixture exclusion counts: {"NO_SCHEDULED_EVENTS": 18, "UNMAPPED_TEAM": 2}
- [INFO] {"league": "E0", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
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
- [EXCLUSION] {"league": "P1", "fixture": "Maritimo vs Braga", "error": "UNMAPPED_TEAM", "unmapped_home": null, "unmapped_away": "Braga"}
- [EXCLUSION] {"league": "P1", "fixture": "FC Porto vs C.D. Nacional", "error": "UNMAPPED_TEAM", "unmapped_home": "FC Porto", "unmapped_away": null}
- [INFO] {"league": "SC0", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
