# Nutrition5k Ingredient Analysis

This repository contains the analysis notebook, its six input CSV files, exported analysis results, available figures, and the LaTeX manuscript source.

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

