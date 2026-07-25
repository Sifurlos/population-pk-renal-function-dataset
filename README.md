# Population Pharmacokinetic Dataset Across Renal Function Groups with Concentration–Time Profiles and Individual PK Parameters

## Overview

This repository contains a population pharmacokinetic dataset comprising demographic and clinical covariates, individual pharmacokinetic parameters, and longitudinal concentration–time observations.

The dataset includes:

- **500 unique subjects**
- **7,500 concentration records**
- **15 sampling times per subject**
- Four renal-function groups: `healthy`, `mild`, `moderate`, and `severe`
- Three dose regimens: `single_100mg`, `single_200mg`, and `multiple_100mg_bid`
- Individual pharmacokinetic parameters and subject-level covariates

> **Important before public release:** Confirm the study/data provenance, units, binary-variable coding, ethical permission for sharing, and the negative ALT/AST values documented in [`DATA_QUALITY.md`](DATA_QUALITY.md).

## Repository Structure

```text
.
├── data/
│   ├── concentration_data.csv
│   ├── full_data_raw.csv
│   ├── pk_parameters.csv
│   └── population_data.csv
├── scripts/
│   └── validate_dataset.py
├── CITATION.cff
├── CODEBOOK.md
├── DATA_DICTIONARY.csv
├── DATA_QUALITY.md
├── LICENSE
├── RELEASE_NOTES.md
├── checksums.sha256
└── README.md
```

## Data Files

| File | Rows | Columns | Description |
|---|---:|---:|---|
| `data/concentration_data.csv` | 7,500 | 6 | Long-format concentration–time observations, dose information, and below-quantification-limit flags |
| `data/population_data.csv` | 500 | 14 | Subject-level demographic, renal-function, laboratory, lifestyle, and genotype covariates |
| `data/pk_parameters.csv` | 500 | 10 | Individual pharmacokinetic parameters |
| `data/full_data_raw.csv` | 500 | 23 | Subject-level merged table containing all columns from `population_data.csv` and `pk_parameters.csv` |

The files are linked using `subject_id`. Each subject has one row in the subject-level files and 15 rows in `concentration_data.csv`.

## Dataset Composition

### Renal-function groups

| Group | Subjects |
|---|---:|
| Healthy | 200 |
| Mild | 125 |
| Moderate | 100 |
| Severe | 75 |

### Dose regimens

| Regimen | Subjects |
|---|---:|
| `single_100mg` | 172 |
| `single_200mg` | 157 |
| `multiple_100mg_bid` | 171 |

### Sampling times

The concentration file contains observations at:

`0, 0.25, 0.5, 1, 1.5, 2, 3, 4, 6, 8, 12, 24, 36, 48, and 72`

The time unit should be confirmed against the study protocol before publication.

## Variable Documentation

Detailed definitions, coding notes, and proposed units are provided in:

- [`CODEBOOK.md`](CODEBOOK.md)
- [`DATA_DICTIONARY.csv`](DATA_DICTIONARY.csv)

Units marked as **verify** must be checked against the study protocol or manuscript before release.

## Quick Start

### Python

```python
import pandas as pd

population = pd.read_csv("data/population_data.csv")
pk = pd.read_csv("data/pk_parameters.csv")
concentration = pd.read_csv("data/concentration_data.csv")

subject_level = population.merge(pk, on="subject_id", validate="one_to_one")
analysis_data = concentration.merge(subject_level, on="subject_id", validate="many_to_one")
```

### R

```r
population <- read.csv("data/population_data.csv")
pk <- read.csv("data/pk_parameters.csv")
concentration <- read.csv("data/concentration_data.csv")

subject_level <- merge(population, pk, by = "subject_id")
analysis_data <- merge(concentration, subject_level, by = "subject_id")
```

## Validation

Run the included validation script from the repository root:

```bash
python scripts/validate_dataset.py
```

The script checks file existence, expected columns, row counts, unique subject counts, duplicate keys, cross-file consistency, and SHA-256 checksums.

## Data Quality and Limitations

The supplied files have no missing values and are internally consistent. However, several items must be verified before public release:

1. The exact units for concentration, clearance, volume, AUC, and laboratory variables.
2. The coding of `sex` and `smoking`.
3. The provenance of the dataset: simulated, experimentally generated, or derived from another source.
4. The public-sharing and ethics requirements if the records represent human participants.
5. Three negative ALT values and one negative AST value in the supplied data.

See [`DATA_QUALITY.md`](DATA_QUALITY.md) for the full report.

## Citation

After the Zenodo record is published, cite the dataset in the following form:

> **[Author surname], [Initials]. (2026). Population Pharmacokinetic Dataset Across Renal Function Groups with Concentration–Time Profiles and Individual PK Parameters (Version 1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.XXXXXXXX**

Update `CITATION.cff` with the final creator information, GitHub URL, and Zenodo DOI. GitHub will then display a **Cite this repository** link.

## Related Publication

Add the associated paper citation and DOI here after acceptance or publication.

## License

This dataset is released under the [Creative Commons Attribution 4.0 International License](LICENSE). Users may share and adapt the material provided appropriate credit is given.

Before publication, confirm that you own the necessary rights and that the selected license is compatible with institutional, funder, journal, and source-data requirements.

## Version

Current release: **v1.0.0**
