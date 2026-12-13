# Daily Signals V3 — 2026-12-13

As of UTC: 2026-12-13T19:09:21.716375+00:00

**NORMAL SIGNALS: No production-approved signals.**

Historical matches: 22360
Upcoming mapped fixtures: 3
Evaluated cells: 39
Research-qualified candidates: 18

## Research candidates — NOT publication-approved

- Real Madrid vs Osasuna | cards_o15 | research estimate 87.0% | extra_trees, catboost, xgboost
- Lyon vs Marseille | cards_o15 | research estimate 87.0% | extra_trees, catboost, xgboost
- Napoli vs AC Milan | cards_o15 | research estimate 86.4% | extra_trees, catboost, xgboost
- Real Madrid vs Osasuna | corners_o65 | research estimate 91.3% | catboost, logistic, xgboost
- Napoli vs AC Milan | corners_o65 | research estimate 85.1% | catboost, logistic, xgboost
- Lyon vs Marseille | corners_o65 | research estimate 80.8% | catboost, logistic, xgboost
- Real Madrid vs Osasuna | dc_12 | research estimate 86.1% | catboost, logistic, extra_trees
- Napoli vs AC Milan | dc_12 | research estimate 76.1% | catboost, logistic, extra_trees
- Lyon vs Marseille | dc_12 | research estimate 75.2% | catboost, logistic, extra_trees
- Real Madrid vs Osasuna | dc_1x | research estimate 97.2% | logistic, catboost, xgboost
- Napoli vs AC Milan | dc_1x | research estimate 70.8% | logistic, catboost, xgboost
- Real Madrid vs Osasuna | fh_o05 | research estimate 75.6% | logistic, xgboost, catboost
- Napoli vs AC Milan | fh_o05 | research estimate 75.3% | logistic, xgboost, catboost
- Lyon vs Marseille | fh_o05 | research estimate 73.9% | logistic, xgboost, catboost
- Real Madrid vs Osasuna | ft_o15 | research estimate 90.4% | logistic, catboost, xgboost
- Napoli vs AC Milan | ft_o15 | research estimate 81.1% | logistic, catboost, xgboost
- Lyon vs Marseille | ft_o15 | research estimate 78.7% | logistic, catboost, xgboost
- Real Madrid vs Osasuna | home_win | research estimate 88.9% | logistic, xgboost, random_forest

## Holdout research validation

- fh_o05: holdout N=4060, Brier=0.201, selected=logistic, xgboost, catboost
- ft_o15: holdout N=4060, Brier=0.1706, selected=logistic, catboost, xgboost
- ft_o25: holdout N=4060, Brier=0.24522, selected=catboost, hist_gradient_boosting, logistic
- btts: holdout N=4060, Brier=0.24618, selected=catboost, logistic, extra_trees
- home_win: holdout N=4060, Brier=0.23138, selected=logistic, xgboost, random_forest
- draw: holdout N=4060, Brier=0.18919, selected=catboost, logistic, extra_trees
- away_win: holdout N=4060, Brier=0.19723, selected=logistic, catboost, xgboost
- dc_1x: holdout N=4060, Brier=0.19725, selected=logistic, catboost, xgboost
- dc_x2: holdout N=4060, Brier=0.23145, selected=logistic, xgboost, random_forest
- dc_12: holdout N=4060, Brier=0.18919, selected=catboost, logistic, extra_trees
- corners_o65: holdout N=4060, Brier=0.12983, selected=catboost, logistic, xgboost
- cards_o15: holdout N=4060, Brier=0.09748, selected=extra_trees, catboost, xgboost
- cards_o25: holdout N=4060, Brier=0.18902, selected=extra_trees, catboost, xgboost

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
Fixture exclusion counts: {"NOT_PREMATCH": 42, "NO_SCHEDULED_EVENTS": 6, "UNMAPPED_TEAM": 2}
- [EXCLUSION] {"league": "E0", "event_id": "401878746", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E0", "event_id": "401878745", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E0", "event_id": "401878741", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E0", "event_id": "401879208", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E0", "event_id": "401879207", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E1", "event_id": "401880096", "error": "NOT_PREMATCH"}
- [INFO] {"league": "E2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "E3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [EXCLUSION] {"league": "D1", "event_id": "401884706", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "D1", "event_id": "401884707", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "D1", "event_id": "401884702", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "D2", "event_id": "401885022", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "D2", "event_id": "401885028", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "D2", "event_id": "401885021", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "SP1", "event_id": "401882776", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "SP1", "event_id": "401882774", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "SP1", "event_id": "401882768", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "SP2", "event_id": "401883091", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "SP2", "event_id": "401883090", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "SP2", "event_id": "401883092", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "SP2", "event_id": "401883088", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "SP2", "fixture": "Real Valladolid vs Tenerife", "error": "UNMAPPED_TEAM", "unmapped_home": "Real Valladolid", "unmapped_away": null}
- [EXCLUSION] {"league": "I1", "event_id": "401875007", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "I1", "event_id": "401874766", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "I1", "event_id": "401874761", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "I2", "event_id": "401899497", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "I2", "event_id": "401899491", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "I2", "event_id": "401899490", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "I2", "event_id": "401899499", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "I2", "event_id": "401899494", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "F1", "event_id": "401876372", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "F1", "event_id": "401876369", "error": "NOT_PREMATCH"}
- [INFO] {"league": "F2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [EXCLUSION] {"league": "N1", "event_id": "401875514", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "N1", "event_id": "401875518", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "N1", "event_id": "401875512", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "N1", "event_id": "401875519", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "N1", "event_id": "401875520", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "B1", "event_id": "401878919", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "B1", "event_id": "401878918", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "B1", "event_id": "401878916", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "B1", "event_id": "401878917", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "P1", "event_id": "401885374", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "P1", "event_id": "401885370", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "P1", "event_id": "401885367", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "P1", "fixture": "FC Porto vs Estrela", "error": "UNMAPPED_TEAM", "unmapped_home": "FC Porto", "unmapped_away": null}
- [EXCLUSION] {"league": "SC0", "event_id": "401878311", "error": "NOT_PREMATCH"}
- [INFO] {"league": "SC1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
