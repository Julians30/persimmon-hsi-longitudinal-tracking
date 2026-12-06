# Fruit-Disjoint and Matched-Null Validation of Baseline-Referenced Hyperspectral Models for Tracking Persimmon Storage Time

[![Repository audit](https://github.com/Julians30/persimmon-hsi-longitudinal-tracking/actions/workflows/repository-audit.yml/badge.svg)](https://github.com/Julians30/persimmon-hsi-longitudinal-tracking/actions/workflows/repository-audit.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](LICENSE)
[![Version tag](https://img.shields.io/badge/tag-v1.3.2-black.svg)](https://github.com/Julians30/persimmon-hsi-longitudinal-tracking/tree/v1.3.2)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24877550.svg)](https://doi.org/10.5281/zenodo.24877550)
![Python 3.12](https://img.shields.io/badge/Python-3.12-black.svg)

**Journal:** [Journal of Food Measurement and Characterization (Springer)](https://link.springer.com/journal/11694)  
**Manuscript status (Editorial Manager author dashboard, 5 December 2026):** **Submitted** to the *Journal of Food Measurement and Characterization* (Springer Nature), manuscript ID **SEIN-D-26-05814**. **Initial Date Submitted: 5 December 2026; Status Date: 5 December 2026; Current Status: Submitted.** The previously proposed Topical Collection "Intelligent Analysis of Food Quality and Safety" is not confirmed by the status screenshot. This status does **not** indicate reviewer assignment, acceptance or publication.

Code and reproducibility materials for the article:

> Coronel-Reyes, J.; Carvajal Romero, H.R. Fruit-Disjoint and Matched-Null Validation of
> Baseline-Referenced Hyperspectral Models for Tracking Persimmon Storage Time. *Journal of Food Measurement and Characterization* (Springer Nature), manuscript submitted 5 December 2026 (SEIN-D-26-05814); editorial decision pending.

The study reanalyses the public **DeepHS Fruit v2** persimmon (kaki) series with a validation framework for
longitudinal spectral regression: fruit-disjoint nested cross-validation, target-day/session-exclusion stress tests
against matched null models, negative and baseline-mismatch controls, and multiplicity-adjusted paired
fruit-bootstrap inference. The repository contains four robustness reanalyses (notebooks 11–14) that reuse exactly the nested selection of notebook 10. The snapshot corresponding to the article is identified by tag **v1.3.2**, whose exact source commit is recorded in the archive provenance. Its analysis code and reproducibility materials are archived in [Zenodo (DOI: 10.5281/zenodo.24877550)](https://doi.org/10.5281/zenodo.24877550). Later documentation commits add citation metadata without changing that snapshot. The tag is maintained without publishing a GitHub Release.

## Data

| Item | Value |
|---|---|
| Physical fruits | 40 |
| Fruit-day observations | 199 |
| HSI cubes | 793 |
| Cameras | VIS (Specim FX10, 224 bands) and VIS_COR (Corning microHSI 410, 249 bands) |
| Storage days | 0, 1, 2, 3, 4, 6, 7, 8 |

All observations of one physical fruit always stay in the same fold. The outer design has 5 folds of 8 test fruits;
each outer-development set is split into 4 inner folds of 8 fruits for preprocessing and hyperparameter selection.
The raw data are not redistributed here; they are downloaded from the official source and checked by SHA-256.

## Repository structure

```text
persimmon-hsi-longitudinal-tracking/
├── notebooks/              # 00–14 notebooks (00–10 main pipeline; 11–14 robustness reanalyses)
├── data/
│   ├── raw/                # public raw archives (downloaded, not tracked)
│   ├── interim/            # fruit-day spectra written by notebook 01 (not tracked)
│   └── splits/             # frozen fruit-disjoint outer and inner splits
├── results/
│   ├── reference/          # final benchmark summary and run manifest
│   └── manuscript_oof/     # frozen out-of-fold predictions of notebooks 05, 06, 08–10
├── tables/reference/       # benchmark tables of notebook 10
├── figures/reference/      # benchmark figures of notebook 10
├── manuscript/
│   ├── scripts/            # primary contrasts, Table 5 comparison, Figures 1–9, Ridge re-fit check
│   ├── tables/             # outputs of the manuscript scripts
│   └── figures/            # Figures 1–9 of the article (PNG 600 dpi and PDF)
├── scripts/                # data download, notebook runner, repository verifier
├── docs/                   # dataset, notebook map and reproducibility protocol
├── LICENSE                 # MIT
├── CITATION.cff
├── CHANGELOG.md
├── requirements.txt
└── environment.yml
```

## Quick verification (no raw data needed)

```bash
git clone https://github.com/Julians30/persimmon-hsi-longitudinal-tracking.git
cd persimmon-hsi-longitudinal-tracking
pip install -r requirements.txt
python scripts/verify_repository.py
cd manuscript/scripts
python primary_contrasts.py          # C1–C4 with Holm and Bonferroni adjustment
python simplification_vs_final.py    # sparse and virtual panels versus the full spectrum (Table 5)
python make_workflow_figure.py       # Figure 1
python make_figures.py               # Figures 2, 4, 5, 6, 8, 9 (3 and 7 need the fruit-day spectra)
```

The colour versions of Figures 3 and 7 are included in `manuscript/figures/`. The complete frozen
colour-index predictions are available in `manuscript/tables/colour_index_oof.csv`.

See `manuscript/README.md` for the correspondence between scripts, tables and figures of the article.

Additional scripts for simulated colour-index baselines and Supplementary Tables S1–S8 are described in
`manuscript/README.md`.

## Full reproduction from the raw data

```bash
python scripts/download_data.py      # Kaki.zip and annotations, verified by SHA-256
python scripts/run_notebooks.py      # executes notebooks 00–10 (add --stop 14 for 11–14) into exports/executed_notebooks/
cd manuscript/scripts
python make_figures.py --results-root ../../results
python check_ridge_reproduction.py   # independent re-fit of the notebook 10 Ridge model
```

The notebooks can also be run interactively with `jupyter lab`, from `00_data_audit.ipynb` to
`13_wavelength_importance.ipynb`. All analyses use the random seed 20260818. The final benchmark run recorded
Python 3.12.13, NumPy 2.0.2 and pandas 2.2.3; see `docs/REPRODUCIBILITY.md` and `docs/NOTEBOOK_MAP.md`.

## Verification status

- **Verified from the committed files:** the primary contrasts (C1–C4) and the Table 5 comparison are recomputed
  exactly from the frozen out-of-fold predictions (also in CI); Figures 1, 2, 4–6, 8 and 9 are regenerated
  from the committed files (Figures 3 and 7 also need the fruit-day spectra written by notebook 01).
- **Verified from the fruit-day spectra:** an independent re-fit of the notebook 10 Ridge model
  (`manuscript/scripts/check_ridge_reproduction.py`) reproduces all 199 archived predictions (maximum difference
  below 1e-10 days).
- **Raw-data step:** the extraction of the fruit-day spectra from the 793 raw cubes (notebooks 00–01) was not
  re-executed after the notebooks were cleaned for publication. The wavelength handling of notebook 01 was
  corrected in v1.1 and tested on synthetic ENVI cubes; the official wavelength arrays it uses reproduce the
  wavelength grid of the archived spectra exactly.

## Models and metrics

Ridge regression, partial least squares regression (PLSR), RBF support vector regression, Random Forest and Extra
Trees, applied to absolute spectra (single-scan screening) and to SNV spectra referenced to the same fruit at day 0
(Δ-SNV, longitudinal tracking). The primary metric is the fruit-balanced mean absolute error (FB-MAE); MAE, RMSE, R²,
Spearman ρ, ±1-day accuracy, day-balanced MAE and bias are also reported.

## Robustness reanalyses (notebooks 11–14)

All four notebooks share one engine that reproduces the notebook 10 selection exactly: frozen outer 5-fold and
inner 4-fold fruit-disjoint splits, raw or SNV preprocessing and the Ridge alpha (or PLSR components) chosen by
pooled inner fruit-balanced MAE (FB-MAE), and StandardScaler fitted inside every partition. They need the
fruit-day spectra written by notebook 01 and use seeds derived from the project seed 20260818.

- **11 · Within-fruit permutation null** — storage-day labels are permuted within each fruit (N = 1000) and the
  complete nested procedure is repeated for every permuted response. Observed FB-MAE 0.718 days (identical to
  notebook 10) versus a null of 1.85 ± 0.05 days (range 1.66–2.02); *p* = 0.001, the smallest value attainable
  with 1000 permutations. Because storage day and session coincide, this tests the association between spectra
  and the day/session index.
- **12 · Learning curve** — the frozen outer folds are the fixed evaluation set; within each outer fold, nested
  training subsets of 8–32 fruits are balanced over the frozen inner folds (100 replicates; fruit IDs saved).
  Mean FB-MAE falls from 1.69 days (8 fruits) to 0.72 days (32 fruits) and was still decreasing between 28 and
  32 fruits (−0.05 days; fruit-bootstrap 95% CI −0.09 to −0.02). No plateau is claimed.
- **13 · Spectral importance** — Ridge coefficients and PLSR VIP from models fitted on each training fold, and
  20-nm block permutation importance on the held-out fruits with the fold models held fixed. The methods do not
  converge: VIP and coefficient magnitude rank the 408–468 nm region highest, whereas fixed-model permutation
  ranks 589–607 nm and 790–828 nm highest (Spearman ρ between VIP and Ridge permutation importance ≈ 0). Spectral
  information is distributed; no single candidate band is proposed.
- **14 · FB-MAE-aligned null** — adds a constant predictor equal to the fruit-weighted median of the training
  responses (weights 1/n per fruit), under the same target-day exclusion, next to the original mean/median null.
  Δ-SNV Ridge under session exclusion: 1.033 days versus 2.155 (mean null) and 2.031 days (weighted-median null).

These notebooks consume the fruit-day spectra written by notebook 01 and the frozen splits in `data/splits/`.

## Automated checks

GitHub Actions runs on every push: it confirms that the notebooks, splits and reference outputs are unchanged since
the benchmark run, verifies split hashes and fruit-disjoint integrity, checks that notebooks carry no stored outputs,
credentials or environment-specific code, and recomputes the primary contrasts from the frozen predictions.

## Scope

All results come from one acquisition campaign in which storage day coincides with acquisition session. They
describe generalization to unseen fruits of that campaign, not to independent harvest lots or campaigns.

## Data source

DeepHS Fruit project, Cognitive Systems Group, University of Tübingen:
code at https://github.com/cogsys-tuebingen/deephs_fruit and data at
https://cogsys.cs.uni-tuebingen.de/webprojects/DeepHS-Fruit-2023-Datasets/. See `docs/DATASET.md`.

## License and citation

The code is released under the [MIT License](LICENSE), with copyright held by Julián Coronel-Reyes and Héctor Ramiro Carvajal Romero. The DeepHS Fruit data remain subject to the terms of their
original providers. Please cite the [archived software, version 1.3.2](https://doi.org/10.5281/zenodo.24877550), using `CITATION.cff`, and cite the associated article once published.
