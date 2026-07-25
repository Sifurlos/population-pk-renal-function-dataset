# Data Quality Report

## Scope

This report summarizes automated checks performed on the four supplied CSV files on 2026-07-25.

## File-Level Results

| File | Rows | Columns | Missing values | Duplicate key rows |
|---|---:|---:|---:|---:|
| `concentration_data.csv` | 7,500 | 6 | 0 | 0 duplicate `subject_id`–`time` pairs |
| `population_data.csv` | 500 | 14 | 0 | 0 duplicate `subject_id` values |
| `pk_parameters.csv` | 500 | 10 | 0 | 0 duplicate `subject_id` values |
| `full_data_raw.csv` | 500 | 23 | 0 | 0 duplicate `subject_id` values |

## Cross-File Consistency

- All four files contain the same 500 unique subject identifiers.
- Every subject has exactly 15 concentration records.
- Every subject has exactly one dosing regimen.
- `full_data_raw.csv` exactly matches the one-to-one merge of `population_data.csv` and `pk_parameters.csv`.
- Dose labels and dose amounts are internally consistent:
  - `single_100mg` → 100
  - `multiple_100mg_bid` → 100
  - `single_200mg` → 200

## Composition

### Renal-function groups

- Healthy: 200 subjects
- Mild: 125 subjects
- Moderate: 100 subjects
- Severe: 75 subjects

### Dose regimens

- `single_100mg`: 172 subjects
- `single_200mg`: 157 subjects
- `multiple_100mg_bid`: 171 subjects

### BLQ observations

- Quantifiable (`blq = 0`): 3,348 records
- Below quantification limit (`blq = 1`): 4,152 records
- In the supplied data, all BLQ concentrations are below 0.1 and all non-BLQ concentrations are at or above approximately 0.1. Confirm that the intended LLOQ is 0.1 in the stated concentration unit.

## Issues Requiring Review Before Publication

### 1. Negative liver-enzyme values

The following values are negative:

- ALT: 3 records
  - `SUBJ_0027`: −0.866941
  - `SUBJ_0272`: −1.488211
  - `SUBJ_0446`: −3.217124
- AST: 1 record
  - `SUBJ_0379`: −6.549428

If ALT and AST represent raw concentrations or activities in U/L, negative values are generally not physically meaningful. Determine whether these values result from simulation, centering/transformation, measurement correction, or data-generation noise. Correct them or explicitly document the generation rule before public release.

### 2. Units are not embedded in the CSV files

Confirm and document the units for:

- `time`
- `concentration`
- `dose_amount`
- `scr`
- `crcl`
- `albumin`
- `alt`
- `ast`
- `cl`
- `vd`
- `ka`
- `ke`
- `t_half`
- `q`
- `v2`
- `auc_inf`

### 3. Binary coding is undocumented

The files use `0` and `1` for `sex` and `smoking`, but the mappings are not stated. Add the exact definitions to the codebook.

### 4. Data provenance is undocumented

State whether the dataset is:

- Simulated/synthetic
- Experimentally generated
- Extracted from clinical records
- Derived from a published or third-party source

If the data were derived from another source, include the source citation and confirm redistribution rights.

### 5. Human-participant and privacy review

No direct personal identifiers are present in the supplied columns. Nevertheless, if the data represent real human participants, confirm that:

- Public sharing is covered by consent and ethics approval
- The dataset has been appropriately de-identified
- Sharing complies with institutional, national, journal, and funder requirements

## Recommended Release Decision

Do not publish the final Zenodo version until the negative ALT/AST values, units, binary coding, provenance, and sharing permissions have been confirmed.
