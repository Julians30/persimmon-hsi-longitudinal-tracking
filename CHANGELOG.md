# Changelog

## Editorial submission (2026-12-05)

- Editorial Manager confirms submission of *Fruit-Disjoint and Matched-Null Validation of Baseline-Referenced Hyperspectral Models for Tracking Persimmon Storage Time* to **Journal of Food Measurement and Characterization** (Springer Nature), manuscript **SEIN-D-26-05814**.
- **Initial Date Submitted:** 5 December 2026. **Status Date:** 5 December 2026. **Current Status:** Submitted. No acceptance, review completion, or collection assignment is implied.
- Editorial-status documentation only; scientific datasets, code, notebooks, frozen results, tables, and figures remain unchanged.

## v1.3.2 (2026-12-05)

- Corrected the LICENSE copyright holders to Julián Coronel-Reyes and Héctor Ramiro Carvajal Romero, consistent with the manuscript. The MIT permission and warranty terms are unchanged.
- Updated archival citation metadata (DOI 10.5281/zenodo.24877550). Analysis code, notebooks, splits, predictions, tables and figures are unchanged.

## v1.3.1 (2026-12-05)

- Documentation release archived in Zenodo (DOI 10.5281/zenodo.24877228). Analysis code, notebooks, splits,
  predictions, tables and figures are identical to v1.3.0.

## v1.3.0 (2026-12-05)

Robustness reanalyses accompanying the article. The main pipeline (notebooks 00–10), frozen splits and reference
outputs are unchanged.

- Notebooks 11–14 share one engine that reproduces the notebook 10 model selection (frozen inner 4-fold
  fruit-disjoint splits, raw/SNV choice, alpha grid 0.01–1000, pooled inner FB-MAE, scaler fitted inside each
  partition); it reproduces the archived notebook 10 Ridge and PLSR predictions to within 1e-10 days.
- `11_permutation_null.ipynb`: within-fruit permutation null with the full nested procedure repeated for every
  permuted response (N = 1000). Observed 0.718 days versus a null of 1.85 ± 0.05 days; p = 0.001.
- `12_learning_curve.ipynb`: fixed evaluation fruits (frozen outer folds), nested training subsets of 8–32 fruits
  balanced over the frozen inner folds, 100 replicates, training fruit IDs saved; replicate spread and
  fruit-level bootstrap intervals reported separately.
- `13_wavelength_importance.ipynb`: Ridge coefficients and PLSR VIP from training-fold models, and 20-nm block
  permutation importance on held-out fruits with the fold models held fixed.
- `14_fb_aligned_null.ipynb`: fruit-weighted-median constant null under the same target-day exclusion,
  reported next to the matched null.
- All robustness notebooks use seeds derived from the project seed 20260818.

## v1.2.0 (2026-12-04)

- Added the first implementation of the robustness-reanalysis notebooks 11–13 and their outputs.
- Updated `scripts/verify_repository.py`, `scripts/run_notebooks.py` and `docs/NOTEBOOK_MAP.md` accordingly.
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
