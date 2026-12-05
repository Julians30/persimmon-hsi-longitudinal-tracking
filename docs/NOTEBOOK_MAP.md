# Notebook execution map

Run the notebooks in this order for a complete from-raw reproduction:

| Order | Notebook | Main purpose |
|---:|---|---|
| 00 | `00_data_audit.ipynb` | Audit raw archives, annotations, physical HSI records, day mapping, and build the master index |
| 01 | `01_longitudinal_eda.ipynb` | MASK V2 extraction, fruit-day spectra, longitudinal EDA, sensor/side QC |
| 02 | `02_fruit_disjoint_baselines.ipynb` | Freeze fruit-disjoint nested CV and establish Ridge/PLSR/SVR baselines |
| 03 | `03_session_robustness.ipynb` | Session-excluded stress test and matched null |
| 04 | `04_negative_controls.ipynb` | Background/session and baseline-survivorship negative controls |
| 05 | `05_wavelength_selection.ipynb` | Sparse wavelength-selection analysis |
| 06 | `06_virtual_sensor_design.ipynb` | Multivariate virtual filter / sensor simplification |
| 07 | `07_cross_sensor_transfer.ipynb` | VIS ↔ VIS_COR common-grid transfer and calibration |
| 08 | `08_within_fruit_delta.ipynb` | Same-fruit baseline-referenced longitudinal Δ trajectories |
| 09 | `09_baseline_specificity.ipynb` | Self vs mean vs random baseline and scalar-vs-multiband controls |
| 10 | `10_final_ml_benchmark.ipynb` | Final 5-algorithm benchmark with 8 metrics |
| 11 | `11_permutation_null.ipynb` | Within-fruit permutation null; full nested selection repeated for every permutation (N = 1000) |
| 12 | `12_learning_curve.ipynb` | Learning curve: fixed frozen evaluation folds, nested training subsets of 8–32 fruits (100 replicates) |
| 13 | `13_wavelength_importance.ipynb` | Fold-wise Ridge coefficients and PLSR VIP; fixed-model 20-nm block permutation importance |
| 14 | `14_fb_aligned_null.ipynb` | Constant-predictor null aligned with FB-MAE (fruit-weighted median) next to the original null |

## Dependency highlights

- Notebook 01 depends on Notebook 00 outputs.
- Notebook 02 depends on Notebook 01 spectral caches.
- Notebooks 03–07 reuse the frozen splits produced by Notebook 02.
- Notebook 08 reuses outputs from 02 and 03.
- Notebook 09 uses the longitudinal representation established in 08.
- Notebook 10 uses the frozen spectral caches and splits and closes the classical ML benchmark.
- Notebooks 11–14 (robustness reanalyses) reuse the fruit-day spectra written by Notebook 01, the frozen outer and inner splits and the notebook 10 inner-selection rule; notebook 14 also reads the archived out-of-fold predictions in `results/manuscript_oof/`. They write to `results/<id>/` and `figures/<id>/` and do not modify any earlier output.

The frozen split CSVs are also committed under `data/splits/` so manuscript partitions can be independently inspected.
