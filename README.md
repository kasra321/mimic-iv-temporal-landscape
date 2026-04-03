# Characterizing the Temporal Landscape of MIMIC-IV ED

*A Declarative Workflow for Assessing Vital Sign Data Quality and Modeling Potential*

## Overview

This study performs a comprehensive exploratory data analysis of vital sign measurements from the MIMIC-IV Emergency Department dataset to assess data quality and suitability for time-series modeling. We analyzed **10,996,821 vital sign measurements** from **425,087 ED encounters** across **205,504 patients**, using a reproducible SQL-centric workflow built on DuckDB.

## Key Findings

- **High per-timestamp completeness**: 93.3% of measurement timestamps contain at least 5 of 6 target vitals
- **Systematic temperature missingness**: Body temperature accounts for 90.1% of missing values in near-complete sets. Chi-square testing (97,562.66, p < 0.001) confirms this is NOT Missing Completely at Random
- **5-vital configuration improves everything**: Excluding temperature increases complete timestamps by 37%, usable time deltas by 56%, and reduces median time gap from 162 to 105 minutes
- **Conclusion**: MIMIC-IV ED vitals data, when requiring all 6 vitals, is not well-suited for standard RNN/LSTM models. A 5-vital configuration (HR, RR, SpO2, SBP, DBP) substantially improves temporal resolution and data availability

## Repository Structure

```
article/          Full research article (markdown, PDF, HTML) with 17 figures
reports/          Decomposed article sections (abstract through conclusion)
notebooks/        Jupyter notebooks for EDA and LSTM timestep analysis
src/eda/          Python analysis module (21 SQL queries, 15+ plotting functions)
sql/              SQL models (silver extraction, intermediate pivot, EDA mart)
docs/             Article and LSTM tensor design documentation
```

## Reproduction

### Prerequisites

- Python 3.11+
- Access to [MIMIC-IV on FHIR](https://physionet.org/content/mimic-iv-fhir/2.1/) (requires PhysioNet credentialed access)

### Setup

```bash
pip install -e .
```

### Data Preparation

1. Load MIMIC-IV FHIR NDJSON into DuckDB using the bronze ingestion pipeline from [MIMIC-FHIR](https://github.com/kasra321/MIMIC-FHIR)
2. Run `sql/flatten_obs_vitals.sql` to create the silver vitals table
3. Run `sql/vitals_wide.sql` and `sql/vitals_eda.sql` (SQLMesh models) for the gold analytical layer
4. Open `notebooks/EDA_vital_signs.ipynb` to reproduce the analysis

## Provenance

This study was originally developed as part of the [MIMIC-FHIR](https://github.com/kasra321/MIMIC-FHIR) project (SIADS 699 capstone, University of Michigan). When that project pivoted to healthcare utilization analysis, this vitals EDA work was extracted into a standalone repository to preserve it as an independent, citable study.

See [PROVENANCE.md](PROVENANCE.md) for exact commit references.

## Authors

**Team Emergency** — Kasra Afzali, Martin Ho

## License

[MIT](LICENSE)
