# Daily Signals V3 — 2026-12-01

As of UTC: 2026-12-01T22:44:02.591235+00:00

**NORMAL SIGNALS: No production-approved signals.**

Historical matches: 22152
Upcoming mapped fixtures: 0
Evaluated cells: 0
Research-qualified candidates: 0

## Research candidates — NOT publication-approved

None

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
Fixture exclusion counts: {"NOT_PREMATCH": 25, "NO_SCHEDULED_EVENTS": 15}
- [EXCLUSION] {"error": "ZERO_ELIGIBLE_FIXTURES", "detail": "Inspect source coverage, prematch status and unmapped teams"}
- [EXCLUSION] {"league": "E0", "event_id": "401879221", "error": "NOT_PREMATCH"}
- [INFO] {"league": "E1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [EXCLUSION] {"league": "E2", "event_id": "401880712", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E2", "event_id": "401880718", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E2", "event_id": "401880717", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E2", "event_id": "401880716", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E2", "event_id": "401880715", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E2", "event_id": "401880714", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E2", "event_id": "401880713", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E2", "event_id": "401880711", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E2", "event_id": "401880710", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E2", "event_id": "401880709", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E2", "event_id": "401880708", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E2", "event_id": "401880707", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881240", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881239", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881238", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881237", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881236", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881235", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881234", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881233", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881232", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881231", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881229", "error": "NOT_PREMATCH"}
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
- [EXCLUSION] {"league": "SC1", "event_id": "401878525", "error": "NOT_PREMATCH"}
- [INFO] {"league": "SC2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
