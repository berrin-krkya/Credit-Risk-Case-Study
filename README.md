# Credit-Risk-Case-Study

## Project Overview

This project explores a fictional bank credit portfolio as a practical case study in data quality, credit risk analysis, and reporting.

The objective is to build a reproducible workflow that starts with raw banking-style data, applies documented cleaning and validation rules, and gradually develops into a set of portfolio risk analyses and management reports.

**Data status:** All customer and portfolio records in this case study are fictional and created for learning and demonstration purposes.

**Portfolio reference date:** 30 September 2026

## Objectives

- Inspect the structure and quality of raw credit portfolio data.
- Identify duplicate, missing, inconsistent, and unusual values.
- Clean and standardize data while preserving the original raw files.
- Validate relationships between customers, applications, loans, and payment records.
- Build credit portfolio indicators and risk analyses.
- Present findings through PivotTables, visualizations, and a dashboard.

## Tools

- Microsoft Excel
- Power Query
- Git and GitHub

Additional tools may be added as the project develops.

## Repository Structure

```text
Credit-Risk-Case-Study/
├── data/
│   ├── raw/
│   │   └── Kredi_Risk_Vaka_Calismasi_ham_data.xlsx
│   └── processed/
│       └── Kredi_Risk_Vaka_Calismasi_v2.xlsx
├── docs/
│   ├── data-cleaning/
│   └── findings/
├── power-query/
├── Changelog.md
└── README.md
```

- `data/raw/` contains the original source workbook. Raw data is preserved unchanged.
- `data/processed/` contains the working workbook with processed data.
- `docs/data-cleaning/` will contain documentation of cleaning rules and validation steps.
- `docs/findings/` will contain analytical findings.
- `power-query/` will contain exported Power Query M code as it is documented.

## Source Data

The source workbook contains multiple related tables, including:

- Branches (`Subeler`)
- Customers (`Musteriler`)
- Applications (`Basvurular`)
- Loans (`Krediler`)
- Payment history (`OdemeGecmisi`)
- Delinquencies (`Gecikmeler`)
- Economic indicators (`EkonomikGostergeler`)

The tables are kept at their original level of detail rather than being combined into one flat table.
