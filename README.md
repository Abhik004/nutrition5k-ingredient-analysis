# Nutrition5k Ingredient Analysis

This repository contains the analysis notebook, its six input CSV files, exported analysis results, available figures.

## Repository contents

- `notebooks/01_final_analysis_pipeline.ipynb` — final Colab analysis pipeline (3 CV repeats and 200 permutations in final mode).
- `data/` — five of the six CSV inputs required by the notebook (Nutrition5k metadata and FDC/SR28/FNDDS records; see below for the one file you must generate yourself).
- `scripts/build_food_compass_lookup.py` — rebuilds the missing Food Compass lookup file from the official Supplementary Information you download (see below).
- `results/` — exported CSV results, diagnostics, plate-group assignments, and dish-level scores.
- `figures/` — PNG figures present in the supplied analysis-output archive.
- `supplementary/` — excess materials and reports found during research.

## Run the analysis in Google Colab

1. Upload/open `notebooks/01_final_analysis_pipeline.ipynb` in Google Colab.
2. Upload the five CSV files from `data/` when prompted, or place them in the notebook's working directory.
3. **Generate the sixth file, the Food Compass ingredient-score lookup**, following "Data Sources and Licensing" below, and place it alongside the other five before proceeding.
4. Keep the notebook's `MODE = "final"` setting for the paper configuration. The notebook documents `MODE = "fast"` as a smoke-test setting only; do not use fast mode to reproduce final paper results.
5. Run the notebook from top to bottom. It requires `scikit-learn >= 1.6` for the grouped cross-validation configuration.
6. Download and retain the generated output archive and compare the outputs with the checked-in `results/` files.

## Python dependencies

Install the packages listed in `requirements.txt`. Google Colab-specific upload/download helpers are provided by Colab itself.

## Data Sources and Licensing

This repository redistributes some third-party data and excludes other
third-party data, depending on its license. Details below.

### Included in `data/`

- **Nutrition5k** (Thames et al., CVPR 2021), Google Research —
  dish and ingredient metadata, released under **CC BY 4.0**.
  https://github.com/google-research-datasets/Nutrition5k
  Redistributed here under that license; please cite the original paper.

- **USDA FoodData Central / SR28 / FNDDS** — U.S. government work,
  in the **public domain** in the United States, redistributed as-is.
  https://fdc.nal.usda.gov/

### Not included — you must regenerate this file yourself

- **Food Compass** per-ingredient scores (Mozaffarian et al., *Nature
  Food*, 2021). This article is **not** published under a Creative
  Commons license (it is standard-copyright, subscription-access
  content; the per-food scores are published only in its Supplementary
  Information for readers, not released for redistribution). We
  therefore do **not** ship any file containing these scores.

  To reproduce the analysis:
  1. Access the article and its Supplementary Information yourself
     (via institutional or personal subscription, or Nature's own
     access options): https://doi.org/10.1038/s43016-021-00381-y
  2. Extract the Food Compass Score column for the ~8,032 FNDDS food
     items (Supplementary Data referenced in the paper's Data
     Availability statement).
  3. Run `scripts/build_food_compass_lookup.py` with that extracted
     table as input; it joins the scores onto our FNDDS food-code
     mapping and writes the sixth CSV the notebook expects
     (`data/food_compass_lookup.csv`), in the exact schema the
     notebook requires.

  This keeps the repository itself free of redistributed Food Compass
  values while still making the full pipeline exactly reproducible
  from a legitimately obtained copy of the source data.

This code is released under the MIT License (see `LICENSE`). The license
covers only the code in this repository; it does not grant any rights to
the above third-party datasets, which remain governed by their own terms.
