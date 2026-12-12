# Daily Signals V3 — 2026-12-12

As of UTC: 2026-12-12T19:43:05.728635+00:00

**NORMAL SIGNALS: No production-approved signals.**

Historical matches: 22360
Upcoming mapped fixtures: 6
Evaluated cells: 78
Research-qualified candidates: 34

## Research candidates — NOT publication-approved

- Nice vs Lens | cards_o15 | research estimate 91.1% | extra_trees, catboost, xgboost
- Como vs Bologna | cards_o15 | research estimate 86.4% | extra_trees, catboost, xgboost
- Angers vs Strasbourg | cards_o15 | research estimate 86.4% | extra_trees, catboost, xgboost
- Brest vs Troyes | cards_o15 | research estimate 86.4% | extra_trees, catboost, xgboost
- PEC Zwolle vs Excelsior | cards_o15 | research estimate 86.4% | extra_trees, catboost, xgboost
- Real Betis vs Racing Santander | cards_o25 | research estimate 79.2% | extra_trees, catboost, xgboost
- PEC Zwolle vs Excelsior | corners_o65 | research estimate 88.9% | catboost, logistic, xgboost
- Real Betis vs Racing Santander | corners_o65 | research estimate 87.0% | catboost, logistic, xgboost
- Angers vs Strasbourg | corners_o65 | research estimate 87.0% | catboost, logistic, xgboost
- Como vs Bologna | corners_o65 | research estimate 85.1% | catboost, logistic, xgboost
- Nice vs Lens | corners_o65 | research estimate 85.1% | catboost, logistic, xgboost
- Brest vs Troyes | corners_o65 | research estimate 84.2% | catboost, logistic, xgboost
- Como vs Bologna | dc_12 | research estimate 79.0% | catboost, logistic, extra_trees
- PEC Zwolle vs Excelsior | dc_12 | research estimate 79.0% | catboost, logistic, extra_trees
- Real Betis vs Racing Santander | dc_12 | research estimate 78.0% | catboost, logistic, extra_trees
- Brest vs Troyes | dc_12 | research estimate 76.1% | catboost, logistic, extra_trees
- Nice vs Lens | dc_12 | research estimate 75.2% | catboost, logistic, extra_trees
- Angers vs Strasbourg | dc_12 | research estimate 73.2% | catboost, logistic, extra_trees
- Real Betis vs Racing Santander | dc_1x | research estimate 81.6% | logistic, catboost, xgboost
- Como vs Bologna | dc_1x | research estimate 78.4% | logistic, catboost, xgboost
- PEC Zwolle vs Excelsior | dc_1x | research estimate 78.4% | logistic, catboost, xgboost
- Brest vs Troyes | dc_1x | research estimate 76.1% | logistic, catboost, xgboost
- Real Betis vs Racing Santander | fh_o05 | research estimate 75.6% | logistic, xgboost, catboost
- Como vs Bologna | fh_o05 | research estimate 75.6% | logistic, xgboost, catboost
- Nice vs Lens | fh_o05 | research estimate 75.3% | logistic, xgboost, catboost
- PEC Zwolle vs Excelsior | fh_o05 | research estimate 75.3% | logistic, xgboost, catboost
- Angers vs Strasbourg | fh_o05 | research estimate 73.9% | logistic, xgboost, catboost
- Brest vs Troyes | fh_o05 | research estimate 72.3% | logistic, xgboost, catboost
- PEC Zwolle vs Excelsior | ft_o15 | research estimate 82.1% | logistic, catboost, xgboost
- Real Betis vs Racing Santander | ft_o15 | research estimate 81.1% | logistic, catboost, xgboost
- Como vs Bologna | ft_o15 | research estimate 81.1% | logistic, catboost, xgboost
- Nice vs Lens | ft_o15 | research estimate 81.1% | logistic, catboost, xgboost
- Angers vs Strasbourg | ft_o15 | research estimate 78.7% | logistic, catboost, xgboost
- Brest vs Troyes | ft_o15 | research estimate 74.4% | logistic, catboost, xgboost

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
Fixture exclusion counts: {"NOT_PREMATCH": 76, "NO_SCHEDULED_EVENTS": 2, "UNMAPPED_TEAM": 5}
- [EXCLUSION] {"league": "E0", "event_id": "401879206", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E0", "event_id": "401878744", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E0", "event_id": "401878743", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E0", "event_id": "401878742", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E1", "event_id": "401880094", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E1", "event_id": "401880093", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E1", "event_id": "401880091", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E1", "event_id": "401880100", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E1", "event_id": "401880098", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E1", "event_id": "401880097", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E1", "event_id": "401880095", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E1", "event_id": "401880092", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E1", "event_id": "401880090", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E1", "event_id": "401880089", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E2", "event_id": "401880705", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E2", "event_id": "401880062", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E2", "event_id": "401880706", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E2", "event_id": "401880704", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E2", "event_id": "401880703", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E2", "event_id": "401880068", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E2", "event_id": "401880067", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E2", "event_id": "401880066", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E2", "event_id": "401880065", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E2", "event_id": "401880064", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E2", "event_id": "401880063", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881225", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881217", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881228", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881227", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881226", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881224", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881223", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881222", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881221", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881220", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881219", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "E3", "event_id": "401881218", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "D1", "event_id": "401884709", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "D1", "event_id": "401884703", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "D1", "event_id": "401884701", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "D1", "event_id": "401884708", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "D1", "event_id": "401884705", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "D2", "event_id": "401885029", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "D2", "event_id": "401885026", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "D2", "event_id": "401885023", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "D2", "event_id": "401885027", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "SP1", "event_id": "401882771", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "SP1", "event_id": "401882767", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "SP1", "event_id": "401882770", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "SP2", "event_id": "401883089", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "SP2", "event_id": "401883093", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "SP2", "event_id": "401882288", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "SP2", "fixture": "Las Palmas vs RC Celta Fortuna", "error": "UNMAPPED_TEAM", "unmapped_home": null, "unmapped_away": "RC Celta Fortuna"}
- [EXCLUSION] {"league": "I1", "event_id": "401874820", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "I1", "event_id": "401874982", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "I2", "event_id": "401899496", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "I2", "event_id": "401899495", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "I2", "event_id": "401899493", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "I2", "event_id": "401899498", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "I2", "event_id": "401899492", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "F1", "event_id": "401876370", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "F1", "fixture": "Le Havre AC vs Le Mans", "error": "UNMAPPED_TEAM", "unmapped_home": "Le Havre AC", "unmapped_away": null}
- [EXCLUSION] {"league": "F2", "event_id": "401876667", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "F2", "event_id": "401876666", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "F2", "event_id": "401876670", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "N1", "event_id": "401875516", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "N1", "event_id": "401875513", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "B1", "event_id": "401878923", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "B1", "event_id": "401878922", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "B1", "fixture": "Waasland-Beveren vs Cercle Brugge KSV", "error": "UNMAPPED_TEAM", "unmapped_home": "Waasland-Beveren", "unmapped_away": "Cercle Brugge KSV"}
- [EXCLUSION] {"league": "B1", "fixture": "Zulte-Waregem vs Standard Liege", "error": "UNMAPPED_TEAM", "unmapped_home": "Zulte-Waregem", "unmapped_away": null}
- [EXCLUSION] {"league": "P1", "event_id": "401885373", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "P1", "event_id": "401885371", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "P1", "fixture": "Gil Vicente vs Sporting CP", "error": "UNMAPPED_TEAM", "unmapped_home": null, "unmapped_away": "Sporting CP"}
- [EXCLUSION] {"league": "SC0", "event_id": "401878313", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "SC0", "event_id": "401878312", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "SC0", "event_id": "401878310", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "SC1", "event_id": "401878510", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "SC1", "event_id": "401878509", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "SC1", "event_id": "401878508", "error": "NOT_PREMATCH"}
- [EXCLUSION] {"league": "SC1", "event_id": "401878507", "error": "NOT_PREMATCH"}
- [INFO] {"league": "SC2", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
- [INFO] {"league": "SC3", "error": "NO_SCHEDULED_EVENTS", "severity": "INFO"}
