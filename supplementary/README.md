# Supplementary Material

This folder holds everything that was cut from the 6-page conference version of
*"Does Ingredient Identity Add Information Beyond Macronutrients? Predicting
Rule-Based Dietary Scores for Nutrition5k Dishes Under Plate-Grouped
Validation"* so the paper could be shortened from 10 to 6 IEEE pages without
discarding any result. It is referenced once in the paper, in the
"Reproducibility and Code Availability" section, and should be placed at
`supplementary/` in the project GitHub repository
(https://github.com/Abhik004/nutrition5k-ingredient-analysis).

## Contents

- `figs/` — the four figures removed from the main text:
  - `fig_pipeline.md` (text description; originally a TikZ diagram, no PNG) —
    overview of the analysis pipeline (Fig. 1 of the original 10-page draft).
  - `fig_penalty.png` — saturating exponential AMDR penalty curve (original Fig. 2).
  - `fig_groupsizes.png` — distribution of scans per inferred plate group (original Fig. 3).
  - `fig_r2.png` — bar chart of held-out R² by feature set/target, all three samples (original Fig. 4).
  - `fig_amdr_dist.png` — AMDR distribution, full vs. no-SUBSTITUTE cohort (original Fig. 6).
  - `fig_perm.png` — the earlier one-repeat, 50-permutation **global**-shuffle
    diagnostic plot. It is explicitly *not* retained as inferential evidence in
    either the 10-page or 6-page paper (see Methods/Results: "the earlier
    one-repeat, 50-permutation global-null table and figure are not retained
    as inferential evidence"); kept here only for provenance.
- `full_tables.md` — the full versions of Tables III, IV, V and VI (all
  sample rows / all strata / all 11 corrected mappings), of which the 6-page
  paper keeps only the full-sample or most decisive rows.
- `appendix_preliminary_experiment.md` — the complete Appendix A (preliminary
  80/20 random-split experiment) and Table VII, summarised in the 6-page
  paper as one sentence in Discussion ("Effect of validation").
- `extended_methods_and_related_work.md` — the longer Related Work
  subsections (as five separate subsections instead of two paragraphs) and
  the extra Methods detail trimmed for space (full plate-grouping merge
  counts, the full clipping-threshold paragraph, and the full list of
  Nutri-Score rules not applied).
- `original_10page_paper.tex` — the original, complete LaTeX source before
  shortening, kept for full traceability.

## Why these cuts are safe

None of the numbers removed from the main text are new: every one is either
(a) reproduced in full here, or (b) summarised by an equivalent sentence in
the 6-page paper's Results/Discussion (e.g. the no-SUB/no-fish CV and H1
rows, the other eight permutation-null rows, and the nine uncorrected
mapping examples). The paper's conclusions are unchanged.
