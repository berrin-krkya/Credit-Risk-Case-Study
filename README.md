# Credit Risk Case Study

## Project Overview

An end-to-end financial data analysis and credit risk assessment project based on a synthetic banking portfolio.

The project covers data quality assessment, data transformation, portfolio risk measurement, scenario analysis, sensitivity analysis, interactive dashboard development, and management reporting.

The objective is to transform raw banking-style data into structured financial insights and actionable risk management recommendations through a documented analytical workflow.

**Project Status:** Completed

**Portfolio Reference Date:** 30 September 2026

**Data Disclaimer:** All customer, transaction, and portfolio records are synthetic and intended solely for analytical and demonstration purposes.

## Project Objectives

- Assess data quality and identify financial and operational inconsistencies.
- Clean and transform raw datasets while maintaining data integrity and traceability.
- Perform cross-table validation and reconciliation.
- Develop portfolio-level financial and credit risk indicators.
- Evaluate credit risk across products, regions, customer segments, credit score bands, and origination cohorts.
- Assess portfolio vulnerability through stress testing and sensitivity analysis.
- Develop an interactive management dashboard.
- Translate analytical findings into financial insights and management recommendations.

## Tools & Technologies

| Tool | Application |
|---|---|
| Microsoft Excel | Financial analysis, conditional calculations, lookup functions and reporting |
| Power Query | Data cleaning, transformation and cross-table validation |
| Power Pivot | Data modeling and dynamic portfolio analysis |
| DAX | Reusable financial and credit risk measures |
| PivotTables & PivotCharts | Multidimensional analysis and visualization |
| What-if Analysis | Scenario modeling and sensitivity analysis |
| Git & GitHub | Version control and project documentation |

## Dataset Overview

The source workbook contains related banking-style datasets.

| Dataset | Description |
|---|---|
| `Subeler` | Branch information, geographical regions and lending targets |
| `Musteriler` | Customer information, income, segments and credit scores |
| `Basvurular` | Loan applications, requested amounts and credit decisions |
| `Krediler` | Loan disbursements, outstanding balances, interest rates and risk classifications |
| `OdemeGecmisi` | Installment-level payment history |
| `Gecikmeler` | Delinquency and collection records |
| `EkonomikGostergeler` | Economic reference indicators included in the source dataset |

The datasets are maintained at their original levels of detail rather than combined into a single flat table. Raw source data is preserved separately from cleaned and analytical outputs.

## Analytical Workflow

| Module | Scope | Key Deliverable |
|---|---|---|
| 1 | Data Understanding | Dataset structure and business context |
| 2 | Data Quality & Transformation | Cleaned datasets and validation controls |
| 3 | Analytical Data Preparation | Conditional calculations and lookup-based enrichment |
| 4 | Credit Risk Measurement | Portfolio-level financial and risk indicators |
| 5 | Dynamic Portfolio Analysis | Power Pivot, DAX measures and PivotTables |
| 6 | Stress Testing & Sensitivity Analysis | Three stress scenarios and a 36-combination sensitivity matrix |
| 7 | Dashboard Development | Interactive credit risk dashboard |
| 8 | Management Reporting | Financial findings and risk management recommendations |

## Portfolio Overview & Key Risk Indicators

| Indicator | Result |
|---|---:|
| Total Loan Records | 803 |
| Outstanding Loan Accounts | 469 |
| Closed Loan Accounts | 334 |
| Total Historical Disbursement | TRY 91.74 million |
| Outstanding Portfolio Balance | TRY 46.30 million |
| Non-Performing Loan Balance | TRY 1.88 million |
| NPL Ratio | 4.06% |
| PAR 30+ Ratio | 7.90% |
| PAR 90+ Ratio | 4.15% |
| Stage 2 Exposure Ratio | 5.82% |
| Nominal Collateral Coverage | 125.97% |
| Weighted Average Annual Interest Rate | 52.95% |

Risk ratios are calculated using outstanding principal balances rather than loan counts.

## Key Financial Findings

### Asset Quality

- The portfolio recorded an NPL ratio of 4.06% and a PAR 30+ ratio of 7.90%.
- Delinquent exposures outside the existing NPL population represent an additional area of potential credit deterioration.

### Product & Customer Segment Risk

- SME working-capital loans recorded the highest product-level NPL ratio of 8.72%.
- The SME customer segment recorded an NPL ratio of 10.21%, approximately 2.5 times the overall portfolio ratio.
- Overdraft accounts recorded a PAR 30+ ratio of 13.99%, indicating an area for targeted delinquency monitoring.

### Concentration Risk

- Vehicle and personal loans jointly accounted for approximately 70.26% of outstanding portfolio exposure.
- Marmara and Central Anatolia represented approximately 70.74% of the outstanding portfolio, highlighting geographical concentration.

### Credit Score & Vintage Analysis

- Observed credit risk did not decrease consistently across increasing credit score bands.
- The 2024 origination cohort recorded the highest NPL ratio of 10.14%.
- The 2024 and 2025 origination cohorts exhibited elevated delinquency ratios.

These findings support targeted portfolio monitoring while recognizing the limitations of synthetic data and point-in-time analysis.

## Stress Testing & Sensitivity Analysis

Developed an illustrative portfolio stress model using two mutually exclusive credit risk exposure pools and hypothetical collateral valuation shocks.

Three scenarios were evaluated:

| Indicator | Base Case | Moderate Stress | Severe Stress |
|---|---:|---:|---:|
| NPL Ratio | 4.06% | 4.85% | 5.74% |
| Additional NPL Exposure | TRY 0 | TRY 364,471 | TRY 777,898 |
| Nominal Collateral Coverage | 125.97% | 107.07% | 88.18% |

Under the severe stress scenario, the NPL ratio increased by 1.68 percentage points, while nominal collateral coverage declined below 100%.

A two-variable sensitivity analysis evaluated 36 combinations of hypothetical migration rates.

- NPL sensitivity range: 4.06%–7.04%.
- The portfolio NPL ratio was approximately 1.81 times more sensitive to PAR-based migration assumptions than to eligible Stage 2 migration assumptions.

The model represents conditional portfolio sensitivity rather than a calibrated default probability or expected credit loss forecast.

## Interactive Credit Risk Dashboard

Developed an interactive Excel dashboard supported by Power Pivot, DAX, PivotCharts, GETPIVOTDATA, and synchronized Slicers.

### Dashboard Components

- Five dynamic portfolio KPI cards.
- Product-level credit risk analysis.
- Regional portfolio concentration analysis.
- Customer segment risk analysis.
- Credit score band analysis.
- Origination-year risk analysis.
- Two portfolio-level stress testing charts.
- Six interactive filtering dimensions.

Portfolio KPIs and analytical charts respond dynamically to selected filters. Stress testing charts represent the overall portfolio independently of Slicer selections.

## Management Report

Prepared an eight-page English-language management report translating analytical outputs into financial findings, risk implications, and proposed management actions.

The report covers:

- Executive Summary
- Portfolio Overview & Asset Quality
- Concentration Risk
- Credit Score & Vintage Analysis
- Stress Testing & Sensitivity Analysis
- Management Recommendations
- Data Quality & Model Limitations

**[View Management Report (PDF)](reports/Credit_Risk_Management_Report.pdf)**

## Project Deliverables

| Deliverable | File |
|---|---|
| Raw Banking Dataset | [Source Workbook](data/raw/Kredi_Risk_Vaka_Calismasi_ham_data.xlsx) |
| Final Analytical Workbook & Dashboard | [Excel Workbook](data/processed/Kredi_Risk_Vaka_Calismasi_v2.xlsx) |
| Management Report | [PDF Report](reports/Credit_Risk_Management_Report.pdf) |
| Technical Development History | [Changelog](Changelog.md) |

## Repository Structure

```text
Credit-Risk-Case-Study/
├── data/
│   ├── raw/
│   │   └── Kredi_Risk_Vaka_Calismasi_ham_data.xlsx
│   └── processed/
│       └── Kredi_Risk_Vaka_Calismasi_v2.xlsx
├── reports/
│   └── Credit_Risk_Management_Report.pdf
├── Changelog.md
└── README.md
```

- `data/raw/` — Original synthetic source data.
- `data/processed/` — Cleaned datasets, financial analyses, stress testing models and interactive dashboard.
- `reports/` — Final management report.
- `Changelog.md` — Detailed record of data quality checks, analytical methodology, development activities and findings.

## Data Quality & Model Limitations

- The analysis is based on synthetic data and does not represent an actual financial institution.
- Unresolved source-data inconsistencies are retained as documented review flags.
- Operational NPL classifications and source IFRS 9 stages are not fully equivalent.
- Vintage analysis represents a point-in-time comparison rather than historical month-on-book performance.
- Stress parameters are hypothetical and are not calibrated against historical default observations.
- The stress model does not estimate PD, LGD, EAD, ECL or regulatory capital requirements.
- Nominal collateral coverage does not represent guaranteed recovery or realized loss protection.
- Scenario Summary outputs require regeneration when underlying stress assumptions change.

## Project Conclusion

This project demonstrates a complete analytical workflow, from raw data quality assessment and financial data transformation to credit risk measurement, scenario modeling, interactive reporting, and management-oriented financial interpretation.

All eight analytical modules have been completed within the defined project scope.
