# Data Dictionary

| **Variable Name** | **Description** | **Data Type** | **Role in Analysis** | **Origin** |
|---|---|---|---|---|
| **`home_win`** | 1 if the home team's final score is higher than the visitor's, else 0 | Boolean (0/1) | **Target** | Derived (`home_final_score > away_final_score`) |
| `gid` | Game ID: home team code + date (YYYYMMDD) + game number (0 = single game, 1/2 = doubleheader) | Text | Identifier; grouping key for game-level tables | Located |
| `date` | Game date (YYYYMMDD) | Numeric (integer) | Orders plays chronologically | Located |
| `season` | Season when the game occurred | Numeric (integer) | Grouping | Derived from `date` |
| `home_team` | Team abbreviation for the home team | Text | Identifier | Derived from `batteam` |
| `away_team` | Team abbreviation for the away team | Text | Identifier | Derived from `pitteam` |
| `run_diff_6` | Home score minus visitor score after 6 innings (positive = home team leading) | Numeric (integer) | KPI | Derived (`h_after6 - v_after6`) |
| `home_win_pct` | Home team's winning record derived from the `home_win` field as number of wins divided by number of games played calculated up to, but not including, the current game | Numeric (rational) | KPI | Derived from `home_win` |
| `away_win_pct` | Same as `home_win_pct`, but for the away team | Numeric (rational) | KPI | Derived from `home_win` |
| `home_final_score` | Final box score for the home team for each game. Taken from the final play of each game accounting for home runs. | Numeric (integer) | Intermediate input to `home_win` | Derived from final play |
| `away_final_score` | Same as `home_final_score`, but for the away team | Numeric (integer) | Intermediate input to `home_win` | Derived from final play |
| `home_perf_index` | Calculated as `home_win_pct - away_win_pct` to indicate home or away team advantage based on record. | Numeric (rational) | KPI | Derived from `home_win_pct` and `away_win_pct` |
| `home_hits_6` | Total number of hits that occurred while the home team is batting through the end of the sixth inning of a given game. Sum of `single`, `double`, `triple`, and `hr`. | Numeric (integer) | KPI | Derived from `single`, `double`, `triple`, and `hr` |
| `away_hits_6` | Same as `home_hits_6`, but for the away team | Numeric (integer) | KPI | Derived from `single`, `double`, `triple`, and `hr` |
| `home_walks_6` | Total number of walks to first base by the home team while batting through the sixth inning of a given game. | Numeric (integer) | KPI | Derived from `walk` |
| `away_walks_6` | Same as `home_walks_6`, but for the away team | Numeric (integer) | KPI | Derived from `walk` |
| `home_k_6` | Total number of strikeouts while the home team is pitching/fielding through the sixth inning of a given game. | Numeric (integer) | KPI | Derived from `k` |
| `away_k_6` | Same as `home_k_6`, but for the away team | Numeric (integer) | KPI | Derived from `k` |
| `home_steals_6` | Sum of occurrences of stealing second base, stealing third base, and stealing home plate by the home team through the sixth inning of a given game. Derived by summing `sb2`, `sb3`, and `sbh` occurrences by the home team. | Numeric (integer) | KPI | Derived from `sb2`, `sb3`, and `sbh` |
| `away_steals_6` | Same as `home_steals_6`, but for the away team | Numeric (integer) | KPI | Derived from `sb2`, `sb3`, and `sbh` |
| `home_errors_6` | Total number of errors committed while the home team is fielding through the sixth inning of a given game. Derived by summing `e1`, `e2`, `e3`, `e4`, `e5`, `e6`, `e7`, `e8`, and `e9` occurrences by the home team. | Numeric (integer) | KPI | Derived from `e1`, `e2`, `e3`, `e4`, `e5`, `e6`, `e7`, `e8`, and `e9` |
| `away_errors_6` | Same as `home_errors_6`, but for the away team | Numeric (integer) | KPI | Derived from `e1`, `e2`, `e3`, `e4`, `e5`, `e6`, `e7`, `e8`, and `e9` |
| `total_runs_6` | Combined runs scored by both teams after six innings | Numeric (integer) | KPI | Derived (`h_after6 + v_after6`) |
| `OBP_home` | On-base percentage reflects the percentage of plate appearances that result in the batting team's player getting on base. For `OBP_home`, the value is an average for the entire home team that is calculated over the course of a given season up to, but not including, the current game. It is calculated as `(home_hits_total + walk + hbp) / (ab + walk + hbp + sf)`, where `home_hits_total` is an intermediate derived field similar to `home_hits_6` but including hits that occurred after the sixth inning. | Numeric (rational) | KPI | Derived (`(home_hits_total + walk + hbp) / (ab + walk + hbp + sf)`) |
| `OBP_away` | Same as `OBP_home`, but for the away team | Numeric (rational) | KPI | Derived (`(away_hits_total + walk + hbp) / (ab + walk + hbp + sf)`) |
| `home_inn7` | Runs scored by the home team in the seventh inning. | Numeric (integer) | Intermediate input to `home_late_runs` | Derived from `inn7` |
| `home_inn8` | Runs scored by the home team in the eighth inning | Numeric (integer) | Intermediate input to `home_late_runs` | Derived from `inn8` |
| `home_inn9` | Runs scored by the home team in the ninth inning | Numeric (integer) | Intermediate input to `home_late_runs` | Derived from `inn9` |
| `away_inn7` | Runs scored by the away team in the seventh inning | Numeric (integer) | Intermediate input to `away_late_runs` | Derived from `inn7` |
| `away_inn8` | Runs scored by the away team in the eighth inning | Numeric (integer) | Intermediate input to `away_late_runs` | Derived from `inn8` |
| `away_inn9` | Runs scored by the away team in the ninth inning | Numeric (integer) | Intermediate input to `away_late_runs` | Derived from `inn9` |
| `home_late_runs` | Average runs scored in late innings (7, 8, and 9) in previous season games for the home team, not including the current game. | Numeric (rational) | KPI | Derived from `home_inn7`, `home_inn8`, and `home_inn9` |
| `away_late_runs` | Same as `home_late_runs`, but for the away team | Numeric (rational) | KPI | Derived from `away_inn7`, `away_inn8`, and `away_inn9` |
