# Nutrition5k Ingredient Analysis

This repository contains the revised analysis notebook, its six input CSV files, exported analysis results, available figures, and the LaTeX manuscript source.

## Repository contents

- `notebooks/01_final_analysis_pipeline.ipynb` — final Colab analysis pipeline (3 CV repeats and 200 permutations in final mode).
- `data/` — the six CSV inputs required by the notebook.
- `results/` — exported CSV results, diagnostics, plate-group assignments, and dish-level scores.
- `figures/` — PNG figures present in the supplied analysis-output archive.
- `paper/main.tex` — LaTeX manuscript source supplied with the project.
- `paper/figs/` — copies of the two available analysis figures for convenient paper asset reference.

## Run the analysis in Google Colab

1. Upload/open `notebooks/01_final_analysis_pipeline.ipynb` in Google Colab.
2. Upload all six CSV files from `data/` when prompted, or place them in the notebook's working directory.
3. Keep the notebook's `MODE = "final"` setting for the paper configuration. The notebook documents `MODE = "fast"` as a smoke-test setting only; do not use fast mode to reproduce final paper results.
4. Run the notebook from top to bottom. It requires `scikit-learn >= 1.6` for the grouped cross-validation configuration.
5. Download and retain the generated output archive and compare the outputs with the checked-in `results/` files.

## Python dependencies

Install the packages listed in `requirements.txt`. Google Colab-specific upload/download helpers are provided by Colab itself.

## Data and interpretation notes

The notebook uses the six input files listed below. The repository includes the six CSV files supplied for this project; check the provenance and redistribution permissions for each source before making the repository public. In particular, verify the terms governing Nutrition5k-derived data and any third-party nutrient databases/mappings.

The analysis has important limitations described in the manuscript, including inferred plate groups, proxy-based ingredient mappings, and source-data anomalies. The outputs are analysis artifacts, not clinical or health-outcome validation.

## Manuscript figures: outstanding check

The supplied `main.tex` references these figure filenames: `fig_penalty.png`, `fig_groupsizes.png`, `fig_r2.png`, `fig_null_macro.png`, `fig_perm.png`, and `fig_amdr_dist.png`. The supplied analysis-output archive contains only `model_comparison_r2.png` and `macro_preserving_null.png`. Those two available figures are included in `figures/` and copied into `paper/figs/`; the other four referenced image files were not among the supplied materials. Add the correct originals or update the LaTeX figure references before expecting a complete paper build. No substitute figures have been fabricated.

## Citation and license

Add the appropriate dataset/software citations required by the data providers and your institution. A repository license has intentionally not been selected; choose one only after confirming that you have the rights to license all files you publish. Do not publish restricted source data.
