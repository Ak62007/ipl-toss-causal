# Decision log

Every choice that changes the data, and why it was made. New decisions go at the bottom of their section with a date.

Unless a section gives another date, these decisions were made on 2026-12-15. All of them were made before comparing the toss decision (T) with the match result (Y).

## Teams

Rule: merge two names only if they are the **same franchise**. Elo ratings carry over through a rename, but a new franchise starts fresh.

| Names in the data | Decision | Why |
|---|---|---|
| Delhi Daredevils (2008–2018) / Delhi Capitals (2019–) | Merge → Delhi Capitals | Same franchise, renamed |
| Kings XI Punjab (2008–2020) / Punjab Kings (2021–) | Merge → Punjab Kings | Same franchise, renamed |
| Royal Challengers Bangalore (2008–2023) / Royal Challengers Bengaluru (2024–) | Merge → Royal Challengers Bengaluru | Same franchise, renamed |
| Rising Pune Supergiants (2016) / Rising Pune Supergiant (2017) | Merge → Rising Pune Supergiant | Same franchise, the "s" was dropped |
| Deccan Chargers (2008–2012) / Sunrisers Hyderabad (2013–) | Keep separate | Same city, but a new franchise with a new owner |
| Gujarat Lions (2016–2017) / Gujarat Titans (2022–) | Keep separate | Different franchises, five years apart |
| Pune Warriors (2011–2013) / Rising Pune Supergiant (2016–2017) | Keep separate | Same city, different franchises |

## Venues

Rule: merge two names only if they are the **same physical ground**, because venue stands in for pitch and conditions.

| Names in the data | Decision | Why |
|---|---|---|
| M Chinnaswamy Stadium, Bangalore / Bengaluru | Merge | Same ground, the city was renamed |
| Punjab CA Stadium, Mohali / Punjab CA IS Bindra Stadium, Mohali | Merge | Same ground, renamed |
| Feroz Shah Kotla / Arun Jaitley Stadium, Delhi | Merge | Same ground, renamed |
| Subrata Roy Sahara Stadium / Maharashtra CA Stadium, Pune | Merge | Same ground, renamed |
| Sardar Patel Stadium, Motera / Narendra Modi Stadium, Ahmedabad | Keep separate, split by date: before 2016 = Motera | The old ground was demolished and rebuilt. The raw data uses the new name for 4 matches played at the old ground in 2015 |
| Mohali / Maharaja Yadavindra Singh Stadium, New Chandigarh | Keep separate | Different grounds, although the raw data lists some New Chandigarh matches under the city "Mohali" |

## Cities and seasons

| Problem | Decision | Why |
|---|---|---|
| 51 matches have no city (33 in Dubai, 18 in Sharjah) | Fill in from the venue name | The venue identifies the city |
| Same ground listed under two cities (Bangalore/Bengaluru, Mumbai/Navi Mumbai, Mohali/New Chandigarh) | One city per venue: Bengaluru, Navi Mumbai, New Chandigarh | City will be used to work out the home team |
| Seasons labelled `2007/08`, `2009/10`, `2020/21` | Use the year from the match date: 2008, 2010, 2020 | Each IPL season in the data falls within one calendar year |

## Columns

| Problem | Decision | Why |
|---|---|---|
| `gender`, `match_type` and `overs` never vary | Drop from `matches_clean.csv` | Same value in every match. `overs` is also the scheduled length, not the actual one |
| `winner` is empty for the 16 super-over matches | Add `match_winner`, which uses the super-over winner for them | Elo and the Phase 6 rerun need a winner for every match. Comparing with an empty value would silently count as a loss |

## Covariates

Made on 2026-12-17. Rule: a covariate may only use information available **before** the toss.

| Topic | Decision | Why |
|---|---|---|
| Home team | Only each team's main home city counts. `home_adv` is +1 if the toss winner is at home, -1 if the opponent is, 0 otherwise | Simple, clear rule. Games in second home cities (such as Guwahati or Dharamsala) count as neutral |
| Mumbai in 2022 | Keep the same rule | Almost the whole season was played in Mumbai, Navi Mumbai and Pune, so `home_adv` may overstate Mumbai Indians' advantage that year |
| Team strength | Elo rating: every team starts at 1500, K = 20, and the rating is saved before the match result is used | One number per team that only uses earlier matches. K = 20 is a common choice, fixed before seeing any results |
| Venue chasing record | (earlier chasing wins + 5) / (earlier matches + 10) | Starts every venue at 50%, so venues with few earlier matches do not get extreme values |
| Day or night match | Leave out for now | The data has no start times. Day/night, dew, the forecast and the pitch stay on the list of unmeasured confounders, to be handled in the Phase 6 sensitivity analysis |

## Which matches are excluded

This applies the rule set in [00_framing.md](00_framing.md). Excluded matches stay in `matches_clean.csv` with a flag, except no-results, and are still used for Elo.

| Matches | Count | Decision | Why |
|---|---|---|---|
| No result | 9 | Drop | There is no winner, so Y does not exist |
| D/L method | 23 | Exclude from the main analysis | Rain-affected |
| Target under 20 overs, but no D/L label | 10 | Exclude from the main analysis | Shortened, but the `method` column misses them. Found using `target_overs` |
| Super over | 16 | Exclude from the main analysis | The match was tied |

This leaves **1,185 of 1,243** matches for the main analysis. Phase 6 will rerun it with the D/L, shortened and super-over matches included.
