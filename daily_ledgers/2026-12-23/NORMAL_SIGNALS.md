# Daily Signals V3 — 2026-12-23

As of UTC: 2026-12-23T11:31:30.182666+00:00

**NORMAL SIGNALS: No production-approved signals.**

Historical matches: 22685
Upcoming mapped fixtures: 1
Evaluated cells: 13
Research-qualified candidates: 6

## Research candidates — NOT publication-approved

- Arbroath vs Inverness Caledonian Thistle | cards_o15 | research estimate 90.4% | extra_trees, catboost, xgboost
- Arbroath vs Inverness Caledonian Thistle | corners_o65 | research estimate 82.2% | logistic, catboost, extra_trees
- Arbroath vs Inverness Caledonian Thistle | dc_12 | research estimate 72.7% | catboost, logistic, xgboost
- Arbroath vs Inverness Caledonian Thistle | dc_x2 | research estimate 77.7% | logistic, xgboost, lightgbm
- Arbroath vs Inverness Caledonian Thistle | fh_o05 | research estimate 71.2% | logistic, extra_trees, xgboost
- Arbroath vs Inverness Caledonian Thistle | ft_o15 | research estimate 73.0% | logistic, catboost, xgboost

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
Fixture exclusion counts: {"NO_SCHEDULED_EVENTS": 18, "UNMAPPED_TEAM": 1}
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
- [INFO] {"league": "P1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC0", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [EXCLUSION] {"league": "SC1", "fixture": "Ayr United vs Greenock Morton", "error": "UNMAPPED_TEAM", "unmapped_home": "Ayr United", "unmapped_away": "Greenock Morton"}
- [INFO] {"league": "SC2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
