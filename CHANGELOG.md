# Changelog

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

- 2026-11-13: Identified Foods (MDPI) as the journal in the README and manuscript documentation, and added the associated manuscript to CITATION.cff.

- Updated manuscript authorship to Delgado-Vera, Coronel-Reyes, Vergara-Lozano and Haro-Sarango, consistent with the latest manuscript.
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

Release accompanying the submitted article.

- Eleven analysis notebooks (00–10), frozen fruit-disjoint splits and reference benchmark outputs, unchanged
  since the benchmark run.
- Added `results/manuscript_oof/`: frozen out-of-fold predictions of notebooks 05, 06 and 08–10.
- Added `manuscript/`: scripts for the multiplicity-adjusted primary contrasts (C1–C4, Holm and Bonferroni),
  the spectral-simplification comparison against the final full-spectrum model, an independent re-fit check of
  the notebook 10 Ridge model, and Figures 1–9 of the article (PNG 600 dpi and PDF).
- Added the MIT License and updated `CITATION.cff` to the final author list.
- GitHub Actions now also recomputes the primary contrasts from the frozen predictions on every push.
