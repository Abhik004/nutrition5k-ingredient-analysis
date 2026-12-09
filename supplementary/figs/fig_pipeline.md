# Fig. 1 Analysis pipeline overview

The figure is a TikZ flow diagram (not a PNG) with the
following nodes and arrows, reproduced here in text form

```
Nutrition5k (4,768 dishes, 27,225 ingredient rows)
        |
        v
Ingredient mapping (FNDDS / Food Compass, FDC / SR28 + overrides)
        |
        v
Dish-level targets (AMDR, Food Compass, Nutri-Score, NRF9.3)
        |
        v
Fixed cohort n=4,643 (n=2,477 no-SUB)
        |
        v  (also feeds into CV below)

Nutrition5k
        |
        v
Plate groups (timestamp + nested ingredient sets)
        |
        v
Nested grouped CV: XGBoost, depth in {3,5}; Presence / Macros / Combined
        |
        v
NB t-test + Holm, bootstrap CI
        |
        v
Permutation nulls (ridge, XGBoost) + sensitivity runs
```

The "Fixed cohort" box feeds into the "Nested grouped CV" box as well
(the cohort restriction and the plate grouping are applied together before
cross-validation).
