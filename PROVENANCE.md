# Provenance

This repository was extracted from [kasra321/MIMIC-FHIR](https://github.com/kasra321/MIMIC-FHIR) on 2026-04-03.

## Why

The MIMIC-FHIR project pivoted from vital sign time-series analysis to healthcare utilization comparison (MIMIC-IV vs Synthea). The vitals EDA work — a complete study with rigorous statistical testing, 17 publication-quality figures, and a full research article — was extracted into this standalone repository to preserve it as an independent, citable study.

## Source Commits

| Artifact | Commit | Description |
|----------|--------|-------------|
| Article, figures, src/eda, primary notebook | `8fb1a7c` | EDA vitals notebook refactored |
| Decomposed reports (9 sections) | `f9d3958` | Updated reports with 5 vitals |
| 3-vital EDA notebook | `a1ca8b9` | EDA 3 vitals, sequence length and delta |
| 5vs LSTM timestep notebook | `beb102d` | 5vs EDA |
| 6vs LSTM timestep notebook | `beb102d` | 5vs EDA (6vs file also present) |
| SQL models (flatten, wide, EDA) | `c144097` | Last version before pivot |
| Wiki docs | Current HEAD | Temporal-Landscape-Article.md, LSTM-Tensor-Design.md |

## Parent Repository

- **Repo**: https://github.com/kasra321/MIMIC-FHIR
- **Wiki article**: https://github.com/kasra321/MIMIC-FHIR/wiki/Temporal-Landscape-Article
- **Pivot commit**: `ad60304` — "Pivot to healthcare utilization: remove vitals EDA modules"
