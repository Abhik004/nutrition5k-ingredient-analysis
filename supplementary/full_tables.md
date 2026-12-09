# Full tables

## Plate-grouped nested CV (XGBoost): held-out R² (RMSE) per target and feature set, all three samples

| Sample | Feature set (#features) | AMDR | Food Compass | Nutri-Score | NRF9.3 |
|---|---|---|---|---|---|
| Full (n=4643) | Presence (181) | 0.594 (8.98) | 0.758 (12.62) | 0.735 (3.46) | 0.704 (38.93) |
| Full (n=4643) | Macros (4) | **0.990** (1.41) | 0.878 (8.95) | 0.873 (2.40) | 0.911 (21.42) |
| Full (n=4643) | Combined (185) | 0.985 (1.72) | **0.961** (5.06) | **0.949** (1.51) | **0.958** (14.70) |
| No-SUB (n=2477) | Presence (109) | 0.666 (8.02) | 0.823 (11.66) | 0.812 (3.36) | 0.825 (33.26) |
| No-SUB (n=2477) | Macros (4) | **0.985** (1.68) | 0.899 (8.79) | 0.904 (2.40) | 0.925 (21.84) |
| No-SUB (n=2477) | Combined (113) | 0.979 (2.00) | **0.958** (5.66) | **0.965** (1.46) | **0.965** (14.96) |
| No fish (n=4420) | Presence (173) | 0.604 (8.98) | 0.768 (12.51) | 0.746 (3.45) | 0.711 (39.30) |
| No fish (n=4420) | Macros (4) | **0.990** (1.43) | 0.877 (9.10) | 0.872 (2.45) | 0.912 (21.73) |
| No fish (n=4420) | Combined (177) | 0.986 (1.71) | **0.962** (5.06) | **0.953** (1.49) | **0.957** (15.12) |



## H1 (Combined vs. Macros), all three samples

| Sample | Target | ΔMSE | Rel. red. | 95% boot CI | p(Holm) |
|---|---|---|---|---|---|
| Full | AMDR | −0.97 | −49.1% | [−1.14, −0.81] | <0.001 |
| Full | Food Compass | 54.45 | 68.0% | [49.44, 59.89] | <0.001 |
| Full | Nutri-Score | 3.47 | 60.2% | [3.00, 3.98] | <0.001 |
| Full | NRF9.3 | 242.54 | 52.9% | [201.32, 281.57] | <0.001 |
| No-SUB | AMDR | −1.16 | −41.2% | [−1.57, −0.78] | 0.0093 |
| No-SUB | Food Compass | 45.23 | 58.9% | [36.73, 53.53] | 0.0014 |
| No-SUB | Nutri-Score | 3.60 | 63.0% | [2.92, 4.38] | <0.001 |
| No-SUB | NRF9.3 | 253.71 | 53.5% | [181.98, 324.24] | 0.0067 |
| No fish | AMDR | −0.85 | −41.5% | [−1.03, −0.68] | <0.001 |
| No fish | Food Compass | 57.21 | 69.0% | [51.69, 63.25] | <0.001 |
| No fish | Nutri-Score | 3.78 | 62.9% | [3.28, 4.33] | <0.001 |
| No fish | NRF9.3 | 243.46 | 51.5% | [201.23, 284.16] | <0.001 |



## Macro-preserving permutation null, Food Compass, all strata and samples

| Learner / sample | Strata (type, number) | Macros R² real/null | Real gain | Null gain, mean [95% range] | p |
|---|---|---|---|---|---|
| Ridge | Energy/fat/protein, 11 | 0.476/0.242 | 0.272 | 0.447 [0.329, 0.553] | 1.000 |
| Ridge | Energy/fat/protein, 20 | 0.476/0.286 | 0.272 | 0.428 [0.330, 0.539] | 1.000 |
| Ridge | Energy/fat/protein, 26 | 0.476/0.282 | 0.272 | 0.431 [0.320, 0.544] | 0.995 |
| Ridge | Energy/fat/protein, 38 | 0.476/0.309 | 0.272 | 0.408 [0.312, 0.532] | 0.990 |
| Ridge | Food group, 12 | 0.476/0.351 | 0.272 | 0.383 [0.287, 0.481] | 0.990 |
| **XGBoost** | **Energy/fat/protein, 38** | **0.878/0.823** | **0.083** | **0.122 [0.089, 0.157]** | **0.995** |
| Ridge, no fish | Energy/fat/protein, 11 | 0.475/0.258 | 0.289 | 0.442 [0.332, 0.554] | 1.000 |
| Ridge, no fish | Energy/fat/protein, 20 | 0.475/0.307 | 0.289 | 0.420 [0.317, 0.523] | 0.995 |
| Ridge, no fish | Energy/fat/protein, 26 | 0.475/0.306 | 0.289 | 0.420 [0.317, 0.523] | 0.990 |
| Ridge, no fish | Energy/fat/protein, 38 | 0.475/0.344 | 0.289 | 0.390 [0.298, 0.508] | 0.975 |
| Ridge, no fish | Food group, 12 | 0.475/0.351 | 0.289 | 0.397 [0.303, 0.495] | 0.990 |
| **XGBoost, no fish** | **Energy/fat/protein, 38** | **0.877/0.824** | **0.085** | **0.122 [0.087, 0.159]** | **0.980** |



## Corrected ingredient mappings (all 11 rows)

| Ingredient | Before → after | Evidence |
|---|---|---|
| pepper | black pepper → raw green bell pepper | Nutrition5k values match bell pepper; 747 dishes |
| fish | cod → cooked Chinook salmon | ≈13% fat in Nutrition5k |
| tofu | firm → soft (nigari) | 0.73 vs. 1.44 kcal/g |
| roasted potatoes | baked, no fat → roasted with oil (FNDDS 2021–23) | 1.41 vs. 0.93 kcal/g |
| chicken thighs | raw → cooked, roasted | 1.77 vs. 1.21 kcal/g |
| turkey bacon | unprepared → microwaved | 3.80 vs. 2.26 kcal/g |
| bulgur | cooked → dry | 3.42 kcal/g observed |
| figs | raw → dried | 2.75 kcal/g observed |
| cream | light → heavy whipping | 3.36 kcal/g observed |
| pilaf | dry mix → prepared pilaf | 1.59 vs. 3.59 kcal/g |
| celery root | celery → celeriac | identity correction |


