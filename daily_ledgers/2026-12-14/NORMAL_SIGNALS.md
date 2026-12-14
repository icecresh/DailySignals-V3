# Daily Signals V3 — 2026-12-14

As of UTC: 2026-12-14T20:57:31.359720+00:00

**NORMAL SIGNALS: No production-approved signals.**

Historical matches: 22360
Upcoming mapped fixtures: 0
Evaluated cells: 0
Research-qualified candidates: 0

## Research candidates — NOT publication-approved

None

## Holdout research validation

- fh_o05: holdout N=4060, Brier=0.20108, selected=logistic, xgboost, catboost
- ft_o15: holdout N=4060, Brier=0.17058, selected=logistic, catboost, xgboost
- ft_o25: holdout N=4060, Brier=0.24508, selected=catboost, hist_gradient_boosting, logistic
- btts: holdout N=4060, Brier=0.24617, selected=catboost, logistic, extra_trees
- home_win: holdout N=4060, Brier=0.23136, selected=logistic, xgboost, random_forest
- draw: holdout N=4060, Brier=0.18918, selected=catboost, logistic, extra_trees
- away_win: holdout N=4060, Brier=0.19723, selected=logistic, catboost, xgboost
- dc_1x: holdout N=4060, Brier=0.19724, selected=logistic, catboost, xgboost
- dc_x2: holdout N=4060, Brier=0.23135, selected=logistic, xgboost, random_forest
- dc_12: holdout N=4060, Brier=0.1892, selected=catboost, logistic, extra_trees
- corners_o65: holdout N=4060, Brier=0.12981, selected=catboost, logistic, xgboost
- cards_o15: holdout N=4060, Brier=0.09748, selected=extra_trees, catboost, xgboost
- cards_o25: holdout N=4060, Brier=0.18902, selected=extra_trees, catboost, xgboost

## Independent production audit

Production approval: BLOCKED
Blocking reasons: 18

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
- NO_EVALUATED_MARKETS
- NO_VERIFIED_FIXTURES
- SOURCE_WARNINGS

## Exclusions and warnings

Competition coverage is limited to configured leagues with available historical and fixture sources; not all global football.
Card events are yellow cards only, pending verified settlement rules.
Unmapped fixture names and missing source data are excluded.
Research-qualified is NOT equivalent to publication-authorized.

Configured competitions: 19
Fixture exclusion counts: {"NOT_PREMATCH": 7, "NO_SCHEDULED_EVENTS": 13}
- [EXCLUSION] {"error": "ZERO_ELIGIBLE_FIXTURES", "detail": "Inspect source coverage, prematch status and unmapped teams"}
- [EXCLUSION] {"league": "E0", "event_id": "401879205", "error": "NOT_PREMATCH"}
- [INFO] {"league": "E1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "E2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "E3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "D1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "D2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [EXCLUSION] {"league": "SP1", "event_id": "401882772", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "SP2", "event_id": "401882289", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "I1", "event_id": "401875032", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "I1", "event_id": "401874783", "error": "NOT_PREMATCH"}
- [INFO] {"league": "I2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "F1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [EXCLUSION] {"league": "F2", "event_id": "401876665", "error": "NOT_PREMATCH"}
- [INFO] {"league": "N1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "B1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [EXCLUSION] {"league": "P1", "event_id": "401885368", "error": "NOT_PREMATCH"}
- [INFO] {"league": "SC0", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
