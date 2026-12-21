# Daily Signals V3 — 2026-12-21

As of UTC: 2026-12-21T11:53:46.162627+00:00

**NORMAL SIGNALS: No production-approved signals.**

Historical matches: 22534
Upcoming mapped fixtures: 2
Evaluated cells: 26
Research-qualified candidates: 12

## Research candidates — NOT publication-approved

- Rio Ave vs Benfica | away_win | research estimate 75.0% | logistic, xgboost, catboost
- Rio Ave vs Benfica | cards_o25 | research estimate 82.6% | extra_trees, catboost, xgboost
- Chelsea vs Aston Villa | cards_o25 | research estimate 79.5% | extra_trees, catboost, xgboost
- Chelsea vs Aston Villa | corners_o65 | research estimate 87.0% | logistic, catboost, xgboost
- Rio Ave vs Benfica | corners_o65 | research estimate 80.3% | logistic, catboost, xgboost
- Rio Ave vs Benfica | dc_12 | research estimate 73.7% | catboost, logistic, xgboost
- Chelsea vs Aston Villa | dc_12 | research estimate 72.6% | catboost, logistic, xgboost
- Rio Ave vs Benfica | dc_x2 | research estimate 89.2% | logistic, xgboost, catboost
- Chelsea vs Aston Villa | fh_o05 | research estimate 75.2% | logistic, xgboost, catboost
- Rio Ave vs Benfica | fh_o05 | research estimate 74.4% | logistic, xgboost, catboost
- Chelsea vs Aston Villa | ft_o15 | research estimate 81.2% | logistic, catboost, xgboost
- Rio Ave vs Benfica | ft_o15 | research estimate 77.6% | logistic, catboost, xgboost

## Holdout research validation

- fh_o05: holdout N=4061, Brier=0.20238, selected=logistic, xgboost, catboost
- ft_o15: holdout N=4061, Brier=0.16928, selected=logistic, catboost, xgboost
- ft_o25: holdout N=4061, Brier=0.24326, selected=catboost, logistic, xgboost
- btts: holdout N=4061, Brier=0.24625, selected=catboost, logistic, xgboost
- home_win: holdout N=4061, Brier=0.23016, selected=logistic, xgboost, catboost
- draw: holdout N=4061, Brier=0.19101, selected=catboost, logistic, xgboost
- away_win: holdout N=4061, Brier=0.19705, selected=logistic, xgboost, catboost
- dc_1x: holdout N=4061, Brier=0.19711, selected=logistic, xgboost, catboost
- dc_x2: holdout N=4061, Brier=0.23018, selected=logistic, xgboost, catboost
- dc_12: holdout N=4061, Brier=0.191, selected=catboost, logistic, xgboost
- corners_o65: holdout N=4061, Brier=0.12885, selected=logistic, catboost, xgboost
- cards_o15: holdout N=4061, Brier=0.09792, selected=extra_trees, xgboost, catboost
- cards_o25: holdout N=4061, Brier=0.19096, selected=extra_trees, catboost, xgboost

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
Fixture exclusion counts: {"NO_SCHEDULED_EVENTS": 15, "UNMAPPED_TEAM": 3}
- [INFO] {"league": "E1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "E2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "E3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "D1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "D2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [EXCLUSION] {"league": "SP1", "fixture": "Athletic Club vs Real Betis", "error": "UNMAPPED_TEAM", "unmapped_home": "Athletic Club", "unmapped_away": null}
- [EXCLUSION] {"league": "SP2", "fixture": "RC Celta Fortuna vs Eldense", "error": "UNMAPPED_TEAM", "unmapped_home": "RC Celta Fortuna", "unmapped_away": null}
- [INFO] {"league": "I1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "I2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "F1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "F2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "N1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "B1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [EXCLUSION] {"league": "P1", "fixture": "FC Famalicao vs FC Porto", "error": "UNMAPPED_TEAM", "unmapped_home": "FC Famalicao", "unmapped_away": "FC Porto"}
- [INFO] {"league": "SC0", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
