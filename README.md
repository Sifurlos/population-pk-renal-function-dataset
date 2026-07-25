# Population Pharmacokinetic Dataset Across Renal Function Groups with Concentration–Time Profiles and Individual PK Parameters

**Version** 1.0.0
**Release date** 2026-07-25
**DOI** (to be assigned after Zenodo publication)

---

## Overview

This dataset contains simulated population pharmacokinetic (PK) data for 500 subjects across four renal‑function groups (**healthy**, **mild**, **moderate**, and **severe** impairment). It includes:

- Rich concentration–time profiles after single or multiple oral dosing.
- Individual PK parameters (clearance, volume of distribution, absorption rate, etc.).
- Demographic and clinical covariates (age, weight, sex, BMI, serum creatinine, genotype, etc.).

The data are intended for model‑based analyses, covariate exploration, and PK simulation studies in renally impaired populations.

---

## Files

| File                       | Description                                                                       | Rows  | Columns |
| -------------------------- | --------------------------------------------------------------------------------- | ----- | ------- |
| `concentration_data.csv` | Concentration–time observations (15 time points per subject) with dosing info    | 7,500 | 6       |
| `population_data.csv`    | Subject demographics and baseline covariates (no PK parameters)                   | 500   | 14      |
| `pk_parameters.csv`      | Estimated individual PK parameters (CL, Vd, Ka, Ke, etc.)                         | 500   | 10      |
| `full_data_raw.csv`      | One‑row‑per‑subject merge of `population_data.csv` and `pk_parameters.csv` | 500   | 23      |
| `DATA_QUALITY.md`        | Automated quality checks and issues requiring review before use                   | –    | –      |

All files share the same 500 unique `subject_id` identifiers.

---

## Variables

### `concentration_data.csv`

| Column            | Description                                                                   |
| ----------------- | ----------------------------------------------------------------------------- |
| `subject_id`    | Unique subject identifier                                                     |
| `time`          | Sampling time (unit to be confirmed; see quality report)                      |
| `concentration` | Drug concentration (unit to be confirmed)                                     |
| `dose_regimen`  | Dosing regimen:`single_100mg`, `single_200mg`, or `multiple_100mg_bid`  |
| `dose_amount`   | Dose in mg (100 or 200)                                                       |
| `blq`           | Below quantification limit flag:`1` = BLQ, `0` = quantifiable (LLOQ ~0.1) |

### `population_data.csv`

| Column                                   | Description                                                                                             |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `subject_id`                           | Unique subject identifier                                                                               |
| `population`                           | Renal‑function group:`healthy`, `mild`, `moderate`, `severe`                                   |
| `age`, `weight`, `height`, `bmi` | Continuous covariates (units to be confirmed)                                                           |
| `sex`                                  | Binary (0/1, mapping to be documented)                                                                  |
| `scr`                                  | Serum creatinine (unit to be confirmed)                                                                 |
| `crcl`                                 | Creatinine clearance (unit to be confirmed)                                                             |
| `smoking`                              | Smoking status (0/1, mapping to be documented)                                                          |
| `genotype`                             | `EM`, `IM`, or `PM`                                                                               |
| `albumin`, `alt`, `ast`            | Laboratory values (units to be confirmed;**note negative values in ALT/AST, see quality report**) |

### `pk_parameters.csv`

| Column         | Description                                             |
| -------------- | ------------------------------------------------------- |
| `subject_id` | Unique subject identifier                               |
| `cl`         | Clearance (unit to be confirmed)                        |
| `vd`         | Volume of distribution (unit to be confirmed)           |
| `ka`         | Absorption rate constant (unit to be confirmed)         |
| `ke`         | Elimination rate constant (unit to be confirmed)        |
| `f`          | Bioavailability (fraction)                              |
| `t_half`     | Half‑life (unit to be confirmed)                       |
| `q`          | Inter‑compartmental clearance (unit to be confirmed)   |
| `v2`         | Central compartment volume (unit to be confirmed)       |
| `auc_inf`    | Area under the curve to infinity (unit to be confirmed) |

The `full_data_raw.csv` file combines all columns from `population_data.csv` and `pk_parameters.csv`.

---

## Important Notes and Data Quality

**Please read the accompanying [`DATA_QUALITY.md`](DATA_QUALITY.md) before using this dataset.** It documents:

- Cross‑file consistency (all subjects have complete data).
- Group and dose regimen counts.
- **Critical issues** that require attention:
  - Negative values for ALT (3 records) and AST (1 record).
  - Units are not specified in the CSV files (units must be confirmed and documented).
  - Binary coding for `sex` and `smoking` is not defined.
  - Data provenance is not stated (simulated or real? if real, ethics/privacy).
  - If real human data, public sharing must be approved.

We recommend resolving these issues before using the dataset for any publication or analysis. The negative lab values may be artifacts of data generation; please handle them appropriately.

Negative ALT/AST values are artifacts of the simulation and should be treated as such.This is a simulated dataset generated for research purposes.

---

## License

This dataset is released under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license. You are free to share and adapt the material for any purpose, provided you give appropriate credit.

---

## How to Cite

If you use this dataset in your research, please cite it as:

> *Wang Qiwei*. (2026). Population Pharmacokinetic Dataset Across Renal Function Groups with Concentration–Time Profiles and Individual PK Parameters (Version 1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.XXXXXX

*(Replace `XXXXXX` with the actual Zenodo record number after publication.)*

For citations in manuscripts, the **CITATION.cff** file is included in the repository.

---

## Contact

For questions or issues, please open an issue on this GitHub repository or contact the dataset curator.

---

**Disclaimer**
This dataset is provided as‑is for research purposes. The curator makes no representations about the accuracy or suitability of the data. Users are responsible for validating the data and addressing any quality concerns before use.
