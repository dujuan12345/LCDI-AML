# LCDI-AML: Analysis Code

Supporting analysis code for the study *"External Prognostic Evaluation and Myeloid State Characterization of a Five-gene Score in Acute Myeloid Leukemia"*.

## Download

Download and extract `LCDI_AML_Analysis_Code.zip`.
The archive contains 116 numbered analysis and helper scripts, a workspace preparation utility (`00_prepare_workspace.py`), and a detailed module guide (`README.txt`).

## Analysis Workflow

The numbered modules cover the full computational workflow:

1. `01_Gene_screening` — Differential expression, univariable Cox regression, coexpression, LASSO feature screening, and candidate prioritization (`01_Gene_screening/01_screen_target_genes.R`).
2. `02_Cohorts_and_LCDI` — Cohort preparation, GPL96 frozen Cox model construction (`LCDI`), and clinical variable alignment.
3. `03_Survival_validation` — Unified C-index evaluation, LCDI-versus-MPO comparisons, external cohort validation (including BeatAML2), and fixed-formula bootstrap.
4. `04_Clinical_increment` — Nomogram modeling, single-covariate and joint clinical/genetic baseline increment tests, and decision curve analysis (DCA).
5. `05_Age_and_expression` — Age-group interaction analyses and same-platform expression checks.
6. `06_Bulk_mechanisms` — Bulk pathway/PPI enrichment, signature sensitivity checks, and immune deconvolution.
7. `07_Single_cell_states` — Adult and pediatric patient-level single-cell pseudobulk dual-axis scoring, external/author/malignant label checks, and lineage-controlled analyses.
8. `08_Trajectories_and_TF` — Adult and pediatric myeloid trajectories, UMAP projection, patient-level gene associations, and transcription factor activity.
9. `09_Virtual_perturbation` — Four-target virtual network perturbation (`MPO`, `CASP1`, `GPX4`, `CREB1`) and cross-target pathway integration.
10. `10_qPCR` — Patient-level clinical bone marrow RT-qPCR statistical analyses.
11. `11_Robustness` — Cohort meta-analysis, non-MPO increment evaluation, and feature-selection stability.
12. `12_Figures` and `90_Required_helpers` — Figure generation scripts and shared R/Python helpers.

## Workspace Preparation

Read `README.txt` inside `LCDI_AML_Analysis_Code.zip` before running any module. Because several scripts expect their original relative paths, prepare a clean code workspace first:

```bash
python 00_prepare_workspace.py --list
python 00_prepare_workspace.py --prepare PATH_TO_A_NEW_WORKSPACE
```

The utility verifies SHA256 hashes of all 116 scripts and copies them into a new directory without executing analyses or overwriting existing files.

## Software Environment and Scope

- Historical execution environment: `R 4.5.2` and `Python 3.12.7` (module-specific package requirements are documented inside `README.txt` and individual script headers).
- Public raw datasets remain available from their original repositories; processed analysis tables and compact R objects accompany the manuscript as supplementary materials and are not duplicated in this code archive.
- Input/output paths and package dependencies must be configured for the target machine before executing individual modules.
- All scripts have undergone static syntax and SHA256 integrity checks; a full automated end-to-end rerun on an independent machine is not bundled here.

## License

This analysis code archive is released under the MIT License; see `LICENSE`.
