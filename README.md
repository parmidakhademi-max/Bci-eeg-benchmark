# Bci-eeg-benchmark

Phase 1 baseline for cross-subject motor imagery EEG decoding using classical and Riemannian pipelines with Euclidean Alignment (EA).

## Datasets & Pipelines
- **BNCI2014_001** (9 subjects): `summary.csv`, `per_subject.csv`, `mean_comparison.png`, `per_subject_ea.png`
- **PhysionetMI** (10-subject subset): `summary.csv`, `per_subject.csv`, `mean_comparison.png`, `per_subject_ea.png`
- **Pipelines:** `CSP+LDA`, `TS+LDA`, `MDM` (LOSO evaluation, no EA vs. +EA)

## Structure
- Notebook: `Phase1_classical_mi_ea_benchmark.ipynb`
- Results: `Results/Phase1/`
