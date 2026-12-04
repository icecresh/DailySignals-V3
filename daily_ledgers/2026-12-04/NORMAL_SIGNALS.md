# Daily Signals V3 — 2026-12-04

As of UTC: 2026-12-04T05:17:32.643590+00:00

**NORMAL SIGNALS: No production-approved signals.**

Historical matches: 22193
Upcoming mapped fixtures: 6
Evaluated cells: 78
Research-qualified candidates: 32

## Research candidates — NOT publication-approved

- Pisa vs Sampdoria | cards_o15 | research estimate 91.8% | extra_trees, hist_gradient_boosting, catboost
- Bologna vs AS Roma | cards_o15 | research estimate 86.5% | extra_trees, hist_gradient_boosting, catboost
- Telstar vs FC Groningen | cards_o15 | research estimate 86.1% | extra_trees, hist_gradient_boosting, catboost
- Sheffield United vs West Ham United | cards_o25 | research estimate 80.0% | extra_trees, catboost, xgboost
- Grenoble vs Guingamp | cards_o25 | research estimate 80.0% | extra_trees, catboost, xgboost
- Montpellier vs Nantes | cards_o25 | research estimate 80.0% | extra_trees, catboost, xgboost
- Telstar vs FC Groningen | corners_o65 | research estimate 91.3% | logistic, catboost, lightgbm
- Sheffield United vs West Ham United | corners_o65 | research estimate 86.6% | logistic, catboost, lightgbm
- Pisa vs Sampdoria | corners_o65 | research estimate 86.6% | logistic, catboost, lightgbm
- Bologna vs AS Roma | corners_o65 | research estimate 83.1% | logistic, catboost, lightgbm
- Montpellier vs Nantes | corners_o65 | research estimate 83.1% | logistic, catboost, lightgbm
- Grenoble vs Guingamp | corners_o65 | research estimate 80.8% | logistic, catboost, lightgbm
- Telstar vs FC Groningen | dc_12 | research estimate 77.1% | catboost, logistic, xgboost
- Sheffield United vs West Ham United | dc_12 | research estimate 74.1% | catboost, logistic, xgboost
- Bologna vs AS Roma | dc_12 | research estimate 74.1% | catboost, logistic, xgboost
- Pisa vs Sampdoria | dc_12 | research estimate 74.1% | catboost, logistic, xgboost
- Montpellier vs Nantes | dc_12 | research estimate 72.7% | catboost, logistic, xgboost
- Grenoble vs Guingamp | dc_12 | research estimate 72.5% | catboost, logistic, xgboost
- Pisa vs Sampdoria | dc_1x | research estimate 81.4% | logistic, catboost, xgboost
- Montpellier vs Nantes | dc_1x | research estimate 76.6% | logistic, catboost, xgboost
- Bologna vs AS Roma | dc_x2 | research estimate 79.0% | logistic, xgboost, lightgbm
- Bologna vs AS Roma | fh_o05 | research estimate 78.4% | xgboost, logistic, catboost
- Telstar vs FC Groningen | fh_o05 | research estimate 78.4% | xgboost, logistic, catboost
- Sheffield United vs West Ham United | fh_o05 | research estimate 74.1% | xgboost, logistic, catboost
- Pisa vs Sampdoria | fh_o05 | research estimate 73.6% | xgboost, logistic, catboost
- Montpellier vs Nantes | fh_o05 | research estimate 70.3% | xgboost, logistic, catboost
- Telstar vs FC Groningen | ft_o15 | research estimate 93.0% | logistic, catboost, xgboost
- Bologna vs AS Roma | ft_o15 | research estimate 81.6% | logistic, catboost, xgboost
- Sheffield United vs West Ham United | ft_o15 | research estimate 80.3% | logistic, catboost, xgboost
- Pisa vs Sampdoria | ft_o15 | research estimate 79.5% | logistic, catboost, xgboost
- Montpellier vs Nantes | ft_o15 | research estimate 74.3% | logistic, catboost, xgboost
- Grenoble vs Guingamp | ft_o15 | research estimate 73.2% | logistic, catboost, xgboost

## Holdout research validation

- fh_o05: holdout N=4099, Brier=0.2014, selected=xgboost, logistic, catboost
- ft_o15: holdout N=4099, Brier=0.17152, selected=logistic, catboost, xgboost
- ft_o25: holdout N=4099, Brier=0.24549, selected=catboost, hist_gradient_boosting, extra_trees
- btts: holdout N=4099, Brier=0.24583, selected=catboost, logistic, extra_trees
- home_win: holdout N=4099, Brier=0.23048, selected=logistic, xgboost, lightgbm
- draw: holdout N=4099, Brier=0.18917, selected=catboost, logistic, xgboost
- away_win: holdout N=4099, Brier=0.19818, selected=logistic, catboost, xgboost
- dc_1x: holdout N=4099, Brier=0.19814, selected=logistic, catboost, xgboost
- dc_x2: holdout N=4099, Brier=0.23048, selected=logistic, xgboost, lightgbm
- dc_12: holdout N=4099, Brier=0.18919, selected=catboost, logistic, xgboost
- corners_o65: holdout N=4099, Brier=0.12978, selected=logistic, catboost, lightgbm
- cards_o15: holdout N=4099, Brier=0.09868, selected=extra_trees, hist_gradient_boosting, catboost
- cards_o25: holdout N=4099, Brier=0.18998, selected=extra_trees, catboost, xgboost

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
Fixture exclusion counts: {"NO_SCHEDULED_EVENTS": 8, "UNMAPPED_TEAM": 11}
- [INFO] {"league": "E0", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "E2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "E3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [EXCLUSION] {"league": "D1", "fixture": "Bayern Munich vs SC Paderborn 07", "error": "UNMAPPED_TEAM", "unmapped_home": null, "unmapped_away": "SC Paderborn 07"}
- [EXCLUSION] {"league": "D2", "fixture": "Arminia Bielefeld vs Dynamo Dresden", "error": "UNMAPPED_TEAM", "unmapped_home": null, "unmapped_away": "Dynamo Dresden"}
- [EXCLUSION] {"league": "D2", "fixture": "Energie Cottbus vs VfL Osnabruck", "error": "UNMAPPED_TEAM", "unmapped_home": "Energie Cottbus", "unmapped_away": "VfL Osnabruck"}
- [EXCLUSION] {"league": "SP1", "fixture": "Alavés vs Espanyol", "error": "UNMAPPED_TEAM", "unmapped_home": null, "unmapped_away": "Espanyol"}
- [INFO] {"league": "SP2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [EXCLUSION] {"league": "F1", "fixture": "Toulouse vs Paris Saint-Germain", "error": "UNMAPPED_TEAM", "unmapped_home": null, "unmapped_away": "Paris Saint-Germain"}
- [EXCLUSION] {"league": "F2", "fixture": "Annecy vs Stade Laval", "error": "UNMAPPED_TEAM", "unmapped_home": null, "unmapped_away": "Stade Laval"}
- [EXCLUSION] {"league": "F2", "fixture": "Boulogne vs Pau", "error": "UNMAPPED_TEAM", "unmapped_home": null, "unmapped_away": "Pau"}
- [EXCLUSION] {"league": "F2", "fixture": "Clermont Foot vs Metz", "error": "UNMAPPED_TEAM", "unmapped_home": "Clermont Foot", "unmapped_away": null}
- [EXCLUSION] {"league": "F2", "fixture": "Dijon FCO vs Sochaux", "error": "UNMAPPED_TEAM", "unmapped_home": "Dijon FCO", "unmapped_away": null}
- [INFO] {"league": "B1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [EXCLUSION] {"league": "P1", "fixture": "Sporting CP vs Maritimo", "error": "UNMAPPED_TEAM", "unmapped_home": "Sporting CP", "unmapped_away": null}
- [INFO] {"league": "SC0", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [EXCLUSION] {"league": "SC1", "fixture": "Livingston vs Raith Rovers", "error": "UNMAPPED_TEAM", "unmapped_home": null, "unmapped_away": "Raith Rovers"}
- [INFO] {"league": "SC2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
