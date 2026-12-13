# Data

The train/validation/test splits are fixed. Do not change the original data files.

## digits.npz (real data)

The scikit-learn Digits dataset, derived from the UCI Optical Recognition of Handwritten Digits collection: 1,797 grayscale 8×8 images, pixel intensity 0–16 and labels 0–9. The stratified split uses seed 1405 (1078/359/360).

Sources:
- https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_digits.html
- https://archive.ics.uci.edu/dataset/80/optical+recognition+of+handwritten+digits

Arrays: `images`, `y`, `train`, `val`, `test`. Image corruptions are simulated by the notebook, not part of the original dataset.

## impostor.csv (simulated data)

1,000 games, eight players per game, exactly one impostor. The splits contain 600/200/200 games respectively; no game overlaps two splits. These are simulated behavioral records, not actual Among Us logs. All features represent information available before the vote.

| Column | Meaning |
|---|---|
| game_id | Game identifier |
| player_id | Player identifier within the game |
| tasks_completed | Continuous task completion score out of 10 |
| time_alone | Time spent alone, seconds |
| near_sabotage_events | Number of observed events near a sabotage |
| route_deviations | Route deviation score out of 10 |
| alibi_consistency | Alibi consistency, 0–1 |
| teamwork_score | Teamwork, 0–1 |
| is_impostor | Binary target (1=impostor) |
| split | Fixed game-level split |

## football.csv (real match records)

1,140 real Premier League matches from three full seasons (2021–22, 2022–23 and 2023–24), 380 each. Historical features are calculated from recorded match results, not randomly generated.

Source: OpenFootball/football.json:
- https://github.com/openfootball/football.json
- https://github.com/openfootball/football.json/blob/master/2021-22/en.1.json
- https://github.com/openfootball/football.json/blob/master/2022-23/en.1.json
- https://github.com/openfootball/football.json/blob/master/2023-24/en.1.json

| Column | Meaning |
|---|---|
| season, date, home, away | Match identifiers; display only |
| h_*, a_* | Home and away team features |
| points5, points15 | Average points over previous 5/15 matches (win/draw/loss: 3/1/0) |
| gf5, gf15 | Mean goals for |
| ga5, ga15 | Mean goals against |
| elo | Pre-match Elo, initial rating 1500, K=20, home advantage 65 |
| rest | Rest days, capped at 30 |
| history | Number of prior matches, capped at 15 |
| elo_diff | Home Elo minus away Elo |
| home_goals, away_goals | Same-match result; allowed ONLY in deliberate leakage experiment 3.1 |
| home_win | 1 if home goals > away goals, otherwise 0 |
| split | train/val/test, in chronological season order |

Features use results from strictly earlier match days. Cold-start defaults: average points 1.4, average goals 1.3, Elo 1500, rest 30 days. History carries across seasons. Evaluation is rolling: a previously completed match may be used to form later-match features, but held-out results may not be used to fit or tune the prediction model.
