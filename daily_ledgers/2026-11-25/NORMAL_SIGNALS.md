# Daily Signals V3 — 2026-11-25

As of UTC: 2026-11-25T14:26:57.252651+00:00

**NORMAL SIGNALS: No production-approved signals.**

Historical matches: 21975
Upcoming mapped fixtures: 7
Evaluated cells: 91
Research-qualified candidates: 39

## Research candidates — NOT publication-approved

- Watford vs Blackburn Rovers | cards_o15 | research estimate 91.7% | extra_trees, hist_gradient_boosting, catboost
- Stoke City vs Millwall | cards_o15 | research estimate 91.7% | extra_trees, hist_gradient_boosting, catboost
- Padova vs Sampdoria | cards_o15 | research estimate 91.7% | extra_trees, hist_gradient_boosting, catboost
- Pisa vs Modena | cards_o15 | research estimate 91.7% | extra_trees, hist_gradient_boosting, catboost
- Burnley vs Birmingham City | cards_o15 | research estimate 90.1% | extra_trees, hist_gradient_boosting, catboost
- Mantova vs Arezzo | cards_o15 | research estimate 90.1% | extra_trees, hist_gradient_boosting, catboost
- Bolton Wanderers vs West Bromwich Albion | cards_o15 | research estimate 87.2% | extra_trees, hist_gradient_boosting, catboost
- Bolton Wanderers vs West Bromwich Albion | corners_o65 | research estimate 87.4% | logistic, catboost, xgboost
- Watford vs Blackburn Rovers | corners_o65 | research estimate 87.4% | logistic, catboost, xgboost
- Stoke City vs Millwall | corners_o65 | research estimate 87.4% | logistic, catboost, xgboost
- Burnley vs Birmingham City | corners_o65 | research estimate 86.2% | logistic, catboost, xgboost
- Mantova vs Arezzo | corners_o65 | research estimate 81.1% | logistic, catboost, xgboost
- Padova vs Sampdoria | corners_o65 | research estimate 81.1% | logistic, catboost, xgboost
- Pisa vs Modena | corners_o65 | research estimate 81.1% | logistic, catboost, xgboost
- Stoke City vs Millwall | dc_12 | research estimate 82.0% | catboost, xgboost, logistic
- Bolton Wanderers vs West Bromwich Albion | dc_12 | research estimate 74.0% | catboost, xgboost, logistic
- Pisa vs Modena | dc_12 | research estimate 74.0% | catboost, xgboost, logistic
- Burnley vs Birmingham City | dc_12 | research estimate 72.8% | catboost, xgboost, logistic
- Mantova vs Arezzo | dc_12 | research estimate 72.6% | catboost, xgboost, logistic
- Padova vs Sampdoria | dc_12 | research estimate 72.6% | catboost, xgboost, logistic
- Watford vs Blackburn Rovers | dc_12 | research estimate 70.5% | catboost, xgboost, logistic
- Stoke City vs Millwall | dc_1x | research estimate 86.3% | logistic, catboost, xgboost
- Mantova vs Arezzo | dc_1x | research estimate 75.7% | logistic, catboost, xgboost
- Padova vs Sampdoria | dc_1x | research estimate 75.7% | logistic, catboost, xgboost
- Watford vs Blackburn Rovers | dc_x2 | research estimate 76.9% | xgboost, lightgbm, logistic
- Bolton Wanderers vs West Bromwich Albion | dc_x2 | research estimate 72.1% | xgboost, lightgbm, logistic
- Burnley vs Birmingham City | dc_x2 | research estimate 72.1% | xgboost, lightgbm, logistic
- Bolton Wanderers vs West Bromwich Albion | fh_o05 | research estimate 73.5% | extra_trees, xgboost, logistic
- Burnley vs Birmingham City | fh_o05 | research estimate 73.5% | extra_trees, xgboost, logistic
- Stoke City vs Millwall | fh_o05 | research estimate 73.5% | extra_trees, xgboost, logistic
- Pisa vs Modena | fh_o05 | research estimate 72.3% | extra_trees, xgboost, logistic
- Watford vs Blackburn Rovers | fh_o05 | research estimate 70.2% | extra_trees, xgboost, logistic
- Stoke City vs Millwall | ft_o15 | research estimate 80.8% | logistic, catboost, xgboost
- Bolton Wanderers vs West Bromwich Albion | ft_o15 | research estimate 80.4% | logistic, catboost, xgboost
- Burnley vs Birmingham City | ft_o15 | research estimate 80.4% | logistic, catboost, xgboost
- Pisa vs Modena | ft_o15 | research estimate 80.4% | logistic, catboost, xgboost
- Watford vs Blackburn Rovers | ft_o15 | research estimate 74.6% | logistic, catboost, xgboost
- Mantova vs Arezzo | ft_o15 | research estimate 72.6% | logistic, catboost, xgboost
- Padova vs Sampdoria | ft_o15 | research estimate 71.3% | logistic, catboost, xgboost

## Holdout research validation

- fh_o05: holdout N=4064, Brier=0.20155, selected=extra_trees, xgboost, logistic
- ft_o15: holdout N=4064, Brier=0.17229, selected=logistic, catboost, xgboost
- ft_o25: holdout N=4064, Brier=0.24565, selected=catboost, logistic, xgboost
- btts: holdout N=4064, Brier=0.24639, selected=logistic, catboost, extra_trees
- home_win: holdout N=4064, Brier=0.23059, selected=xgboost, lightgbm, logistic
- draw: holdout N=4064, Brier=0.19004, selected=catboost, xgboost, logistic
- away_win: holdout N=4064, Brier=0.19707, selected=logistic, catboost, xgboost
- dc_1x: holdout N=4064, Brier=0.19707, selected=logistic, catboost, xgboost
- dc_x2: holdout N=4064, Brier=0.23048, selected=xgboost, lightgbm, logistic
- dc_12: holdout N=4064, Brier=0.19, selected=catboost, xgboost, logistic
- corners_o65: holdout N=4064, Brier=0.12943, selected=logistic, catboost, xgboost
- cards_o15: holdout N=4064, Brier=0.09905, selected=extra_trees, hist_gradient_boosting, catboost
- cards_o25: holdout N=4064, Brier=0.19034, selected=extra_trees, catboost, hist_gradient_boosting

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
Fixture exclusion counts: {"NO_SCHEDULED_EVENTS": 17, "UNMAPPED_TEAM": 1}
- [INFO] {"league": "E0", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "E2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "E3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "D1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "D2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SP1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SP2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "I1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [EXCLUSION] {"league": "I2", "fixture": "Cremonese vs US Avellino", "error": "UNMAPPED_TEAM", "unmapped_home": null, "unmapped_away": "US Avellino"}
- [INFO] {"league": "F1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "F2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "N1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "B1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "P1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC0", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC1", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
