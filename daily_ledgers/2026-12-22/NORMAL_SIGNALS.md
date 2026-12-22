# Daily Signals V3 — 2026-12-22

As of UTC: 2026-12-22T11:40:49.658123+00:00

**NORMAL SIGNALS: No production-approved signals.**

Historical matches: 22685
Upcoming mapped fixtures: 0
Evaluated cells: 0
Research-qualified candidates: 0

## Research candidates — NOT publication-approved

None

## Holdout research validation

- fh_o05: holdout N=4171, Brier=0.19987, selected=logistic, extra_trees, xgboost
- ft_o15: holdout N=4171, Brier=0.16837, selected=logistic, catboost, xgboost
- ft_o25: holdout N=4171, Brier=0.24379, selected=catboost, logistic, extra_trees
- btts: holdout N=4171, Brier=0.24543, selected=catboost, logistic, extra_trees
- home_win: holdout N=4171, Brier=0.22859, selected=logistic, xgboost, lightgbm
- draw: holdout N=4171, Brier=0.19079, selected=catboost, logistic, xgboost
- away_win: holdout N=4171, Brier=0.19726, selected=logistic, catboost, xgboost
- dc_1x: holdout N=4171, Brier=0.19725, selected=logistic, catboost, xgboost
- dc_x2: holdout N=4171, Brier=0.2286, selected=logistic, xgboost, lightgbm
- dc_12: holdout N=4171, Brier=0.19074, selected=catboost, logistic, xgboost
- corners_o65: holdout N=4171, Brier=0.12823, selected=logistic, catboost, extra_trees
- cards_o15: holdout N=4171, Brier=0.09733, selected=extra_trees, catboost, xgboost
- cards_o25: holdout N=4171, Brier=0.18889, selected=extra_trees, catboost, xgboost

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
Fixture exclusion counts: {"NO_SCHEDULED_EVENTS": 17, "UNMAPPED_TEAM": 3}
- [EXCLUSION] {"error": "ZERO_ELIGIBLE_FIXTURES", "detail": "Inspect source coverage, prematch status and unmapped teams"}
- [INFO] {"league": "E0", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "E1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [EXCLUSION] {"league": "E2", "fixture": "Mansfield Town vs Leyton Orient", "error": "UNMAPPED_TEAM", "unmapped_home": "Mansfield Town", "unmapped_away": null}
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
- [EXCLUSION] {"league": "P1", "fixture": "Braga vs Académico de Viseu", "error": "UNMAPPED_TEAM", "unmapped_home": "Braga", "unmapped_away": "Académico de Viseu"}
- [EXCLUSION] {"league": "P1", "fixture": "Sporting CP vs Estoril", "error": "UNMAPPED_TEAM", "unmapped_home": "Sporting CP", "unmapped_away": null}
- [INFO] {"league": "SC0", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
