# Changelog

## v1.3.0 (2026-12-05)

Corrections to the robustness reanalyses after internal review. The main pipeline (notebooks 00–10), frozen
splits and reference outputs are unchanged.

- Notebooks 11–13 previously used `RidgeCV` with its default efficient leave-one-out selection (squared error),
  a different alpha grid and forced SNV. They now share one engine that reproduces the notebook 10 selection
  exactly (frozen inner 4-fold fruit-disjoint splits, raw/SNV choice, alpha grid 0.01–1000, pooled inner FB-MAE,
  scaler fitted inside each partition); the engine reproduces the archived notebook 10 Ridge and PLSR
  predictions to within 1e-10 days.
- `11_permutation_null.ipynb`: the full nested procedure is repeated for every permuted response. Observed
  0.718 days versus a null of 1.85 ± 0.05 days; p = 0.001.
- `12_learning_curve.ipynb`: fixed evaluation fruits (frozen outer folds), nested training subsets balanced over
  the frozen inner folds, 100 replicates, training fruit IDs saved; replicate spread and fruit-level bootstrap
  intervals reported separately. The error was still decreasing at 32 fruits; the earlier plateau statement is
  withdrawn.
- `13_wavelength_importance.ipynb`: VIP and coefficients from training-fold models only; block permutation
  importance evaluated on held-out fruits with the fold models held fixed (no refitting). The methods do not
  converge on one band; the earlier 456 nm candidate-band statement is withdrawn.
- New `14_fb_aligned_null.ipynb`: fruit-weighted-median constant null under the same target-day exclusion,
  reported next to the original null.
- All robustness notebooks use seeds derived from the project seed 20260818.

## v1.2.0 (2026-12-04)

- Added three robustness-reanalysis notebooks that build on the frozen fruit-disjoint design:
  - `notebooks/11_permutation_null.ipynb`: within-fruit permutation null (N = 1000). Observed FB-MAE 0.72 days
    versus a null of 1.87 ± 0.02 days, permutation p < 0.001.
  - `notebooks/12_learning_curve.ipynb`: learning curve over 8–32 training fruits (25 replicates, 8-fruit
    hold-out), showing the estimate near its small-sample plateau.
  - `notebooks/13_wavelength_importance.ipynb`: fold-averaged Ridge coefficients, PLS-VIP and grouped (20-nm)
    permutation importance, identifying a candidate band near 456 nm.
- Committed the corresponding outputs under `results/11_permutation_null/`, `results/12_learning_curve/`,
  `results/13_wavelength_importance/` and the matching `figures/` subfolders.
- Updated `scripts/verify_repository.py` and `scripts/run_notebooks.py` to include notebooks 11–13, and
  `docs/NOTEBOOK_MAP.md` accordingly.
- Changed the target journal in the README and CITATION.cff to the *Journal of Food Measurement and
  Characterization* (Springer), Topical Collection "Intelligent Analysis of Food Quality and Safety".
- Updated manuscript authorship to Coronel-Reyes and Carvajal Romero (Universidad Técnica de Machala), with
  ORCID identifiers, consistent with the latest manuscript.

## v1.1.1 (unreleased)

- Added the associated manuscript to CITATION.cff.
- Extended the manuscript documentation to cover simulated colour baselines and Supplementary Materials (Tables S1–S8; Figure S1).
- Regenerated Figures 2, 4, 5, 6, 8, 9 and Supplementary Figure S1 (PDF and PNG) from the frozen predictions, without changing the original analysis notebooks.
- Synchronized the colour manuscript versions of Figures 3 and 7 (PDF and PNG) and the complete frozen colour-index out-of-fold predictions (`manuscript/tables/colour_index_oof.csv`). Regenerating Figures 3 and 7 still requires the archived fruit-day spectra.

## v1.1.0 (2026-10-24)

- `notebooks/01_longitudinal_eda.ipynb`: the Kaki ENVI headers do not carry a wavelength vector, and the
  cleaned v1.0 reader stopped with an error in that case. The reader now uses the official DeepHS camera
  wavelength arrays (224 VIS and 249 VIS_COR bands, `core/spectral_io.py` of the DeepHS code base, commit
  5f47812), as described in Section 2.2 of the article, and checks agreement whenever a header does supply
  wavelengths. These arrays reproduce exactly the wavelength columns of the archived fruit-day spectra.
  No other notebook, split, or reference output changed.
- CI freeze check updated accordingly (notebook 01 excluded; all other frozen paths still compared with the
  benchmark commit).

## v1.0.0 (2026-10-24)

Release accompanying the article manuscript.

- Eleven analysis notebooks (00–10), frozen fruit-disjoint splits and reference benchmark outputs, unchanged
  since the benchmark run.
- Added `results/manuscript_oof/`: frozen out-of-fold predictions of notebooks 05, 06 and 08–10.
- Added `manuscript/`: scripts for the multiplicity-adjusted primary contrasts (C1–C4, Holm and Bonferroni),
  the spectral-simplification comparison against the final full-spectrum model, an independent re-fit check of
  the notebook 10 Ridge model, and Figures 1–9 of the article (PNG 600 dpi and PDF).
- Added the MIT License and updated `CITATION.cff` to the final author list.
- GitHub Actions now also recomputes the primary contrasts from the frozen predictions on every push.
