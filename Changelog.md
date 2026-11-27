## CHANGELOG
All notable changes to this project are documented in this file.



\## \[2026-11-11] — Customer Data: Initial Power Query Cleaning



\### Work Completed



The customer table has been imported into Power Query and processed in a separate output, while the raw source remains unchanged.



Completed checks and transformations include:



\- Detection and removal of exact duplicate customer records using `MusteriNo` and a full-row comparison.

\- Standardization of text fields, including trimming unnecessary spaces.

\- Review of income values, including text cleanup, numeric conversion, and flags for missing, negative, and unusually high values.

\- Standardization of gender and city values.

\- Validation of credit score values against the case-study range of 1–1900.

\- Checks for inconsistent birth and registration dates and customers under 18 at registration.

\- Standardization of customer names and removal of repeated spaces.



Suspicious or missing values are flagged or set aside in separate cleaned columns where appropriate; the original source fields are retained for traceability. Review flags do not automatically mean that a customer record is invalid.




\#[2026-11-11] 

The application table (`Basvurular`) was imported into Power Query for data quality checks and cleaning.

Completed checks and transformations:

- Set appropriate data types for all 13 columns, including text identifiers, dates, and numeric fields.
- Detected and removed 4 exact duplicate records based on `BasvuruNo`.
- Reduced the application table from 1,184 to 1,180 records.
- Standardized `KararDurumu` by trimming spaces, normalizing capitalization, and replacing `Onaylandı` with `Onay`.
- Identified 4 missing and 1 zero value in `TalepTutari_TL`.
- Created `Control_TalepTutari` to flag missing, zero, and negative amounts.
- Created `Temiz_TalepTutari`, preserving valid positive amounts while setting invalid or missing amounts aside as null.
- Set the cleaned amount column to Decimal Number.
- Created `Control_Tarih` to validate the chronological relationship between application and decision dates.

\# Findings

- 13 applications were correctly classified as pending with missing decision dates.
- 6 applications had decision dates earlier than their application dates and were flagged for review.
- 1,161 records passed the date consistency check.

\# Data Integrity Approach

- Original source columns were retained.
- Suspicious dates and amounts were flagged rather than automatically corrected.
- No missing values were filled using estimated amounts.
- Cross-table reference integrity checks have not yet been completed.

\# [2026-11-13]

The credit table (`Krediler`) was imported into Power Query for data quality checks, cleaning, and cross-table validation.

\# Completed Checks and Transformations

- Reviewed 803 credit records across 18 columns.
- Checked the uniqueness of `KrediNo` and `BasvuruNo`. No duplicate identifiers were detected.
- Standardized `SubeKodu` by trimming spaces, converting values to uppercase, and correcting the `S16` format to `S016`.
- Identified 4 annual interest rates recorded on an incorrect scale and divided them by 100 in `Temiz_YillikFaizOrani`.
- Identified 2 zero interest rates and set them to null in the cleaned column.
- Created `Control_FaizOrani` to classify missing, incorrectly scaled, invalid, and normal interest rates.
- Identified 5 missing `KrediDurumu` values and populated the cleaned column using the corresponding `IFRS9_Asama` information.
- Created `Control_KrediDurumu` and `Temiz_KrediDurumu`.
- Created `Control_IFRS9` to identify inconsistencies between credit status, days past due, and IFRS 9 stages.
- Merged `Krediler` with `Basvurular` using `BasvuruNo` to compare disbursed amounts with requested amounts.
- Created `Rate_Usage_Talep` to calculate the ratio between disbursed and requested amounts.
- Created additional control columns to identify unusual differences between disbursed amounts and current principal balances, and between overdue amounts and days past due.

\# Findings

- 7 branch-code formatting inconsistencies were corrected.
- 4 interest rates required scale correction; 2 zero rates were set aside as null.
- 5 missing credit statuses were populated in the cleaned column.
- 4 IFRS 9 stage inconsistencies were flagged for review.
- 3 loans had disbursed amounts at least 5 times higher than their corresponding requested amounts.
- 6 loans had current principal balances higher than their original disbursed amounts.
- 1 loan had a positive overdue amount despite having zero current days past due.
- 3 loans were linked to applications with a rejected decision status.
- All customer references in the credit table matched records in `Musteriler_v2`.

\# Data Integrity Approach

- Original source columns were retained.
- Cleaned values were stored in separate columns where appropriate.
- Suspicious amounts and IFRS 9 inconsistencies were flagged rather than automatically corrected.
- No financial values were adjusted based on assumptions.
- Cross-table checks were performed without flattening the original data structure.


## [2026-11-24] — Payment History Data: Power Query Cleaning

### Completed Checks and Transformations
\# [2026-11-24] — Payment History Data: Power Query Cleaning

.


\# Completed Checks and Transformations

- Reviewed 10,766 payment history records across 9 columns.
- Identified 15 duplicate `OdemeID` entries (30 records forming 15 duplicate pairs) and removed the duplicate rows, reducing the dataset to 10,751 records.
- Identified 5 payments with payment dates earlier than their corresponding loan disbursement dates.
- Created control flags to identify payments made before loan disbursement.
- Identified 5 orphan loan references (`K399000`–`K399004`), linked to payment records `O799000`–`O799004`.
- Merged the payment history table with the cleaned credit table (`Krediler_v2`) using `KrediNo`.
- Expanded `KullandirimTarihi` and `AylikTaksit_TL` from the credit table for cross-table validation.
- Created `Control_TaksitTutari` to compare payment installment amounts with the corresponding monthly installment amounts in the credit table.
- Created `Control_OdemeTarihi` to classify missing credit references, unpaid installments, payments made before loan disbursement, and normal payment records.
- Created `TemizOdemeKanali`, replacing null payment channel values with `"Ödeme Yok"` while preserving the original `OdemeKanali` column.
- Created `TemizAciklama`, replacing null descriptions with `"Açıklama Yok"` while preserving the original `Aciklama` column.

### Findings

- The payment history dataset was reduced from 10,766 to 10,751 records after duplicate removal.
- All 10,751 remaining `OdemeID` values were verified as unique.
- 3 negative payment amounts were identified and converted to positive values.
- 5 payments were identified as occurring before their corresponding loan disbursement dates.
- 5 orphan loan references were identified and flagged for further review.
- 10,746 payment records matched existing credit records and had installment amounts consistent with the corresponding monthly installment amounts.
- No installment amount mismatches were detected among the matched records.
- 318 records were classified as unpaid installments based on missing payment dates.
- One additional unpaid-looking record was associated with an orphan loan reference and was therefore classified separately under the missing credit reference category.
- 319 records had null payment channel values and were labeled `"Ödeme Yok"` in the cleaned column.
- 10,384 records had null descriptions, while 48 records were marked as `"Erken Kapama"` and 319 as `"Ödenmedi"`.

### Additional Findings — Overdue Payments Data

- Verified the uniqueness of 2,009 overdue payment records.
- Identified and flagged 4 inconsistencies in recorded overdue-day calculations.
- Identified 4 zero-day overdue records requiring business-rule validation.
- Identified 10 inconsistencies between recorded overdue categories and calculated overdue days.
- Identified 24 open overdue records exceeding the 90-day threshold and associated with loans already classified as being in follow-up.
- Reviewed inconsistencies between overdue collection statuses and corresponding loan statuses.
- Validated the relationships between loan identifiers, customer identifiers, and installment numbers.
- Compared overdue amounts and collection information against the payment history dataset.
- Retained unresolved discrepancies as review flags rather than automatically modifying financial records.

### Data Integrity Approach

- Preserved original overdue payment records and source columns.
- Maintained cleaned and calculated fields separately from the original values.
- Distinguished loan-level status from installment-level collection status.
- Retained discrepancies requiring additional source-system validation.
- Completed the primary Power Query cleaning and cross-table reconciliation phase.

---

## [2026-11-24 – 2026-11-27] — Analytical Data Preparation and Excel-Based Reporting

### Module 3 — Conditional Calculations and Lookup Functions

### Work Completed

Extended the cleaned credit dataset to support portfolio-level financial analysis and multidimensional risk reporting.

Created the final analytical credit table, `Krediler_v2_2`, while preserving the original and intermediate cleaned datasets.

Completed analytical transformations include:

- Retrieved regional information from the branch dataset using branch identifiers.
- Retrieved branch type information for geographical and operational segmentation.
- Retrieved customer segment information using customer identifiers.
- Integrated customer credit score information into the credit-level analytical dataset.
- Created additional credit score validation and classification fields.
- Classified credit scores into predefined KKB score bands.
- Created days-past-due buckets for delinquency analysis.
- Extracted loan origination years from disbursement dates.
- Standardized analytical references to cleaned credit status and interest rate fields.
- Distinguished closed loans from outstanding credit exposures.
- Established consistent portfolio balance and risk classification criteria across analytical worksheets.

### Excel Functions and Techniques

Applied conditional aggregation, lookup, logical classification, and weighted calculation techniques using Excel functions, including:

- `XLOOKUP`
- `IF`
- `IFS`
- `AND`
- `OR`
- `SUMIF`
- `SUMIFS`
- `COUNTIF`
- `COUNTIFS`
- `AVERAGEIF`
- `SUMPRODUCT`
- `IFERROR`
- `YEAR`
- `FILTER`

Structured table references were used to improve calculation traceability and maintain consistency across analytical outputs.

### Analytical Worksheets Created

#### Delinquency Analysis — `Analiz_Gecikme`

- Classified loans into five delinquency buckets:
  - 0 days
  - 1–29 days
  - 30–59 days
  - 60–89 days
  - 90+ days
- Calculated total loan counts by delinquency bucket.
- Calculated outstanding loan counts, excluding closed loans.
- Calculated outstanding principal balances by delinquency bucket.
- Calculated overdue installment amounts by delinquency bucket.
- Reconciled delinquency classifications against the total credit portfolio.
- Distinguished overdue installment amounts from outstanding principal exposure.

#### Product-Level Analysis — `Analiz_Urun`

Performed comparative analysis across five credit products:

- Personal loans.
- Vehicle loans.
- Housing loans.
- SME working-capital loans.
- Overdraft accounts (KMH).

Calculated:

- Application counts.
- Approved application counts.
- Application approval rates.
- Loan counts.
- Total disbursement amounts.
- Outstanding principal balances.
- Average interest rates.
- Non-performing loan counts.
- Non-performing loan balances.

Reviewed relationships between application decisions, loan disbursements, and outstanding credit exposure.

#### Regional Analysis — `Analiz_Bolge`

Performed geographical portfolio analysis across seven regions.

Calculated:

- Branch counts by region.
- Annual regional lending targets.
- Loan counts.
- Historical disbursement amounts.
- 2026 disbursement amounts.
- Regional lending target achievement ratios.
- Outstanding principal balances.
- Overdue installment amounts.

Identified regional exposure concentration and established the analytical basis for geographical risk reporting.

#### Customer Segment Analysis — `Analiz_Segment`

Analyzed the portfolio across three customer segments:

- Retail.
- Retail Premium.
- SME.

Calculated:

- Customer counts.
- Average customer credit scores.
- Loan counts.
- Total disbursement amounts.
- Outstanding principal balances.
- Overdue installment amounts.

Distinguished customer-level population statistics from loan-level financial exposure.

#### Application Channel Analysis — `Analiz_Kanal`

Analyzed credit applications across four application channels:

- Branch.
- Mobile banking.
- Internet banking.
- Call center.

Calculated:

- Application volumes.
- Approved applications.
- Rejected applications.
- Approval rates.
- Average requested loan amounts.

Compared application activity and approval performance across distribution channels.

### Analytical Data Integrity

- Retained separate source, cleaned, and analytical datasets.
- Maintained structured references between related tables.
- Preserved unresolved data quality exceptions.
- Avoided speculative adjustments to financial amounts.
- Established a consistent reporting reference date of 30 September 2026.

---

## [2026-11-24 – 2026-11-27] — Portfolio Risk Measurement and Financial Analysis

### Module 4 — Credit Portfolio Risk Indicators

### Work Completed

Created the `Modul4_Risk` worksheet to consolidate portfolio-level credit risk indicators and detailed financial risk assessments.

Developed a consistent analytical framework covering:

- Portfolio size.
- Outstanding credit exposure.
- Non-performing loans.
- Portfolio at risk.
- IFRS 9 stage distribution.
- Delinquency.
- Collateral coverage.
- Interest rate exposure.
- Product concentration.
- Geographical concentration.
- Origination-year performance.
- Credit score performance.

### Portfolio Overview

Established the following portfolio baseline as of 30 September 2026:

| Indicator | Result |
|---|---:|
| Total loan records | 803 |
| Outstanding loan accounts | 469 |
| Closed loan accounts | 334 |
| Total historical disbursement | TRY 91,736,000.00 |
| Outstanding principal balance | TRY 46,301,026.65 |
| Total overdue installment amount | TRY 2,767,692.78 |

### Non-Performing Loan Analysis — NPL

- Defined non-performing loans using the cleaned loan status classification.
- Calculated NPL counts and outstanding NPL balances.
- Calculated the balance-weighted NPL ratio using total outstanding portfolio exposure as the denominator.
- Distinguished loan follow-up status from days-past-due classifications and raw IFRS 9 stages.

Results:

| Indicator | Result |
|---|---:|
| NPL accounts | 30 |
| NPL balance | TRY 1,879,646.91 |
| NPL ratio | 4.06% |

### Portfolio at Risk Analysis — PAR

Calculated outstanding credit exposures associated with delinquency thresholds.

| Indicator | Loan Count | Outstanding Balance | Portfolio Ratio |
|---|---:|---:|---:|
| PAR 30+ | 56 | TRY 3,656,697.94 | 7.90% |
| PAR 90+ | 32 | TRY 1,921,997.86 | 4.15% |

Maintained separate definitions for NPL and PAR indicators.

Recognized that NPL, PAR 30+, and PAR 90+ exposures may overlap and must not be added together as independent risk balances.

### IFRS 9 Stage Analysis

- Reviewed the distribution of outstanding credit exposure across source IFRS 9 stages.
- Calculated stage-based loan counts, outstanding balances, and exposure ratios.
- Reviewed relationships between IFRS 9 stages, loan status, and delinquency indicators.
- Retained raw stage classifications where source-system confirmation was unavailable.

Key findings:

- Stage 2 exposure amounted to TRY 2,696,864.65, representing 5.82% of the outstanding portfolio.
- Raw Stage 3 exposure amounted to TRY 1,806,915.83, representing 3.90% of the outstanding portfolio.
- Raw Stage 3 classifications and operational NPL classifications were not fully equivalent.
- Remaining inconsistencies were documented as data quality limitations rather than treated as resolved issues.

### Collateral Coverage Analysis

- Calculated nominal collateral values associated with outstanding loans.
- Calculated the aggregate collateral-to-outstanding-balance ratio.
- Reviewed collateral coverage differences across credit products.
- Identified products without recorded nominal collateral.

Results:

| Indicator | Result |
|---|---:|
| Nominal collateral value | TRY 58,325,000.00 |
| Aggregate collateral coverage ratio | 125.97% |

Recognized that aggregate nominal collateral coverage does not establish loan-level recovery rates, enforceability, or realized loss protection.

### Weighted Interest Rate Analysis

Calculated the outstanding-balance-weighted average annual interest rate.

- Portfolio weighted average interest rate: 52.95%.
- Applied balance weighting to reflect the relative financial importance of outstanding exposures.
- Distinguished the weighted portfolio interest rate from simple arithmetic averages.

### Product-Level Risk Analysis

Calculated product-level:

- Outstanding principal balances.
- Portfolio exposure shares.
- NPL ratios.
- PAR 30+ ratios.
- PAR 90+ ratios.
- Stage 2 exposure ratios.
- Nominal collateral coverage ratios.

Key findings:

- Vehicle loans represented the largest outstanding product exposure.
- Vehicle and personal loans jointly represented approximately 70.26% of total outstanding exposure.
- SME working-capital loans recorded the highest product-level NPL ratio of 8.72%.
- Personal loans contributed approximately TRY 918,577 to NPL balances, representing 48.87% of total NPL exposure.
- Overdraft accounts recorded a PAR 30+ ratio of 13.99%.
- Housing loans had no recorded NPL or PAR 30+ exposure at the reporting date.
- Personal loans and overdraft accounts had no recorded nominal collateral.

### Regional Risk and Concentration Analysis

- Calculated outstanding portfolio balances and regional exposure shares.
- Compared NPL, PAR, and stage-based risk indicators across geographical regions.
- Distinguished geographical concentration from regional credit quality.

Key findings:

- Marmara represented the largest regional exposure, with approximately TRY 21.27 million in outstanding balances.
- Central Anatolia represented approximately TRY 11.48 million in outstanding balances.
- Marmara and Central Anatolia jointly represented approximately 70.74% of outstanding portfolio exposure.
- Marmara's NPL ratio of 2.97% remained below the overall portfolio NPL ratio.
- Regional delinquency and stage-based risk indicators identified additional areas requiring targeted monitoring.

### Customer Segment Risk Analysis

Compared outstanding exposure and credit quality across retail, retail premium, and SME customer segments.

| Customer Segment | NPL Ratio | PAR 30+ Ratio |
|---|---:|---:|
| Retail | 3.48% | 7.37% |
| Retail Premium | 0.46% | 0.46% |
| SME | 10.21% | 14.49% |

Key findings:

- Retail customers represented approximately 87.86% of outstanding portfolio exposure.
- SME customers recorded the highest relative NPL and PAR 30+ ratios.
- SME NPL was approximately 2.5 times the overall portfolio NPL ratio.
- Exposure size and risk ratios were evaluated together when identifying management priorities.

### Origination-Year Analysis — Snapshot Vintage

- Classified loans by origination year from 2023 to 2026.
- Calculated loan counts and outstanding balances by origination cohort.
- Calculated NPL and delinquency ratios for each cohort.
- Compared current credit performance across origination years.

| Origination Year | NPL Ratio | PAR 30+ Ratio |
|---|---:|---:|
| 2023 | 4.54% | 4.54% |
| 2024 | 10.14% | 14.83% |
| 2025 | 6.43% | 14.24% |
| 2026 | 0.00% recorded | 1.27% |

Key findings:

- The 2024 origination cohort recorded the highest relative NPL and PAR 30+ ratios.
- The 2025 cohort also recorded elevated delinquency.
- Loans originated in 2026 had shorter seasoning periods and lower observed delinquency.

The analysis was documented as a point-in-time vintage comparison rather than a historical month-on-book vintage model.

### Credit Score Band Analysis — KKB

Classified valid customer credit scores into five analytical risk bands:

- Below 1,100.
- 1,100–1,299.
- 1,300–1,499.
- 1,500–1,699.
- 1,700 and above.

Missing and invalid scores were handled separately.

Calculated:

- Loan counts by score band.
- Outstanding credit balances.
- NPL counts and ratios.
- PAR 30+ ratios.

Key findings:

- The 1,300–1,499 score band recorded the highest NPL ratio of 5.71% among valid score bands.
- The same band recorded the highest PAR 30+ ratio of 9.98%.
- Observed credit risk did not decrease monotonically as credit scores increased.
- Credit scores were evaluated alongside portfolio composition, exposure size, and customer characteristics.
- Results were not interpreted as formal validation of a credit scoring model.

### Final Validation and Reconciliation

- Reconciled portfolio balances against the cleaned credit dataset.
- Compared totals across product, regional, segment, origination-year, and credit score analyses.
- Standardized financial denominators for outstanding portfolio risk ratios.
- Distinguished account-based indicators from balance-weighted indicators.
- Reviewed inconsistent operational status and IFRS 9 classifications.
- Corrected material analytical formula and classification inconsistencies identified during the review.
- Retained unresolved source-data anomalies as documented limitations.

---

## [2026-11-27] — Dynamic Reporting with Pivot Tables, Power Pivot and DAX

### Module 5 — Data Model and Interactive Portfolio Analysis

### Work Completed

Created the `Modul5_Pivot` worksheet and established a reusable reporting infrastructure using Excel Power Pivot and the Data Model.

Developed multidimensional Pivot Table analyses for:

- Credit products.
- Geographical regions.
- Customer segments.
- Loan origination years.
- KKB credit score bands.

### DAX Measures

Created six reusable DAX measures:

| Measure | Purpose |
|---|---|
| `Acik Portfoy Bakiyesi` | Calculate outstanding portfolio exposure |
| `NPL Bakiyesi` | Calculate non-performing loan balances |
| `NPL Orani` | Calculate the balance-weighted NPL ratio |
| `PAR30 Orani` | Calculate the PAR 30+ exposure ratio |
| `PAR90 Orani` | Calculate the PAR 90+ exposure ratio |
| `Asama2 Orani` | Calculate Stage 2 exposure concentration |

Applied DAX calculation techniques using:

- `CALCULATE`
- `SUM`
- `KEEPFILTERS`
- `DIVIDE`

Designed measures to respond to the selected filter context and maintain consistent outstanding portfolio denominators.

### Pivot Table Structure

Created the following primary analytical Pivot Tables:

- `Pivot_Urun`
- `Pivot_Bolge`
- `Pivot_Segment`
- `Pivot_Vintage`
- `Pivot_KKB`

Additional Pivot Tables were subsequently created to support dashboard KPI cards and independent chart data sources.

### Interactive Filtering

Created six Slicers using the following analytical dimensions:

- `Bolge`
- `UrunTipi`
- `MusteriSegmenti`
- `KullandirimYili`
- `KKB_Bandi`
- `SubeTipi`

Configured Report Connections to support synchronized filtering across the analytical Pivot Tables.

### Validation

- Compared Pivot Table Grand Totals against the previously calculated portfolio baseline.
- Verified consistency between DAX-based risk indicators and Excel-based analytical outputs.
- Tested regional filtering using the Marmara portfolio.
- Established the dynamic calculation infrastructure subsequently used in the management dashboard.

---

## [2026-11-27] — Scenario Analysis, Stress Testing and Sensitivity Analysis

### Module 6 — What-if Analysis and Portfolio Stress Testing

### Work Completed

Created the `Modul6_Stress` worksheet to evaluate the potential impact of illustrative adverse conditions on portfolio credit quality and nominal collateral protection.

Developed a static portfolio stress testing framework based on hypothetical balance migration rates and collateral valuation shocks.

### Base Case Framework

Established a reference portfolio containing:

- Outstanding loan counts.
- Outstanding portfolio balance.
- Existing NPL balance and ratio.
- PAR 30+ balance and ratio.
- PAR 90+ balance and ratio.
- Stage 2 exposure.
- Nominal collateral value.
- Aggregate collateral coverage ratio.

Linked baseline indicators to previously completed financial analyses.

### Stress Scenario Assumptions

Defined three hypothetical stress scenarios.

| Stress Parameter | Base Case | Moderate Stress | Severe Stress |
|---|---:|---:|---:|
| PAR 30+ migration into NPL | 0% | 15% | 30% |
| Eligible Stage 2 migration | 0% | 10% | 25% |
| Nominal collateral haircut | 0% | 15% | 30% |

Created a dynamic scenario selector using Data Validation.

Applied `XLOOKUP` to retrieve the active stress assumptions based on the selected scenario.

### Eligible Risk Exposure and Double-Counting Prevention

Identified two mutually exclusive risk exposure pools:

| Eligible Risk Pool | Outstanding Balance |
|---|---:|
| Open non-NPL exposure with at least 30 days past due | TRY 1,777,051.03 |
| Open non-NPL Stage 2 exposure below 30 days past due | TRY 979,130.16 |
| Total eligible stress exposure | TRY 2,756,181.19 |

Applied conditional aggregation techniques to exclude:

- Closed loans.
- Existing NPL exposures.
- Overlapping exposures between the two stress pools.

Prioritized the delinquency-based risk pool when exposures met both eligibility conditions.

This approach prevented the same outstanding credit exposure from being counted twice in the modeled NPL increase.

### Stress Calculation Framework

Calculated:

- Additional NPL exposure arising from PAR migration.
- Additional NPL exposure arising from eligible Stage 2 migration.
- Total additional NPL exposure.
- Stressed NPL balance.
- Stressed NPL ratio.
- NPL increase in percentage points.
- Nominal collateral value loss.
- Stressed collateral value.
- Stressed collateral coverage ratio.
- Collateral coverage deterioration in percentage points.

### Scenario Analysis Results

| Indicator | Base Case | Moderate Stress | Severe Stress |
|---|---:|---:|---:|
| Additional NPL | TRY 0.00 | TRY 364,470.67 | TRY 777,897.85 |
| NPL balance | TRY 1,879,646.91 | TRY 2,244,117.58 | TRY 2,657,544.76 |
| NPL ratio | 4.06% | 4.85% | 5.74% |
| NPL increase | 0.00 pp | 0.79 pp | 1.68 pp |
| Collateral value loss | TRY 0.00 | TRY 8,748,750.00 | TRY 17,497,500.00 |
| Remaining collateral | TRY 58,325,000.00 | TRY 49,576,250.00 | TRY 40,827,500.00 |
| Collateral coverage | 125.97% | 107.07% | 88.18% |
| Coverage deterioration | 0.00 pp | 18.90 pp | 37.79 pp |

### Scenario Manager

- Configured three scenarios using Excel Scenario Manager.
- Used the active scenario selector as the changing cell.
- Preserved the formula-driven stress parameter structure.
- Created a separate `Scenario Summary` worksheet.
- Generated a comparative report containing eight key stress indicators.
- Reconciled scenario outputs against the independently calculated stress results.
- Replaced cell-address labels with descriptive financial indicator names.

Documented that Scenario Summary is a static report requiring regeneration when the underlying scenario assumptions change.

### Two-Variable Sensitivity Analysis

Developed an additional sensitivity analysis using Excel What-if Data Table.

Selected two independent input variables:

- PAR 30+ migration into NPL.
- Eligible Stage 2 migration into NPL.

Evaluated each input at six levels:

- 0%
- 10%
- 20%
- 30%
- 40%
- 50%

Generated a two-variable matrix containing 36 distinct migration combinations and corresponding stressed NPL ratios.

### Sensitivity Analysis Results

| Stage 2 / PAR Migration | 0% | 10% | 20% | 30% | 40% | 50% |
|---|---:|---:|---:|---:|---:|---:|
| 0% | 4.06% | 4.44% | 4.83% | 5.21% | 5.59% | 5.98% |
| 10% | 4.27% | 4.65% | 5.04% | 5.42% | 5.81% | 6.19% |
| 20% | 4.48% | 4.87% | 5.25% | 5.63% | 6.02% | 6.40% |
| 30% | 4.69% | 5.08% | 5.46% | 5.85% | 6.23% | 6.61% |
| 40% | 4.91% | 5.29% | 5.67% | 6.06% | 6.44% | 6.82% |
| 50% | 5.12% | 5.50% | 5.88% | 6.27% | 6.65% | 7.04% |

Applied conditional formatting to create a risk sensitivity heatmap.

Validated matrix boundaries and selected intermediate combinations against the underlying stress calculation framework.

### Key Financial Findings

- Moderate Stress increased the NPL ratio from 4.06% to 4.85%.
- Severe Stress increased the NPL ratio to 5.74%.
- Severe Stress reduced nominal collateral coverage below 100%, reaching 88.18%.
- The maximum NPL ratio within the sensitivity matrix was 7.04%.
- A 10-percentage-point increase in PAR migration increased the NPL ratio by approximately 0.38 percentage points.
- A 10-percentage-point increase in eligible Stage 2 migration increased the NPL ratio by approximately 0.21 percentage points.
- The portfolio NPL ratio was approximately 1.81 times more sensitive to equal changes in PAR migration assumptions than to eligible Stage 2 migration assumptions.
- The difference in sensitivity resulted from the different outstanding balances of the two eligible exposure pools.

### Stress Model Assumptions and Limitations

- The outstanding portfolio denominator was held constant.
- No additional lending, repayments, recoveries, or write-offs were modeled.
- Stress rates were hypothetical and were not calibrated against historical default observations.
- Migration assumptions were applied to outstanding balances rather than loan counts.
- Eligible Stage 2 migration was assumed to generate additional NPL exposure.
- Uniform nominal collateral haircuts were applied to the outstanding portfolio.
- Collateral value losses were not interpreted as realized credit losses.
- The model did not estimate PD, LGD, EAD, ECL, or capital adequacy.
- Sensitivity outcomes represented conditional model results rather than forecasts of default probabilities.
- Existing source-data limitations remained applicable.

Completed the stress testing module with documented financial findings and model assumptions.

---

## [2026-11-27 – 2026-11-28] — Interactive Credit Risk Dashboard

### Module 7 — Dashboard Design and Data Visualization

### Work Completed

Created the `Modul7_Dashboard` worksheet to consolidate portfolio risk indicators, multidimensional credit analyses, and stress testing results into a management-oriented reporting interface.

Developed an interactive Excel dashboard using:

- Power Pivot.
- DAX measures.
- Pivot Tables.
- Pivot Charts.
- `GETPIVOTDATA`.
- Slicers.
- Formula-linked scenario outputs.
- Standard Excel charts.

### Dynamic KPI Cards

Created five primary KPI cards:

| KPI | General Portfolio Value |
|---|---:|
| Outstanding Portfolio Balance | TRY 46.30 million |
| NPL Ratio | 4.06% |
| PAR 30+ Ratio | 7.90% |
| PAR 90+ Ratio | 4.15% |
| Stage 2 Ratio | 5.82% |

Created the `Pivot_KPI` table using the existing DAX measures.

Linked dashboard KPI cards to the corresponding Pivot Table measures using `GETPIVOTDATA` formulas.

Configured synchronized Slicer connections to support dynamic KPI recalculation under different portfolio selections.

### Product-Level Credit Risk Visualization

Created a clustered column Pivot Chart comparing:

- Product-level NPL ratios.
- Product-level PAR 30+ ratios.

Included all five credit product categories.

Reviewed categories with zero or blank risk values and adjusted Pivot Table display settings to retain relevant product categories.

Identified SME working-capital loans and overdraft exposures as areas of elevated relative credit risk.

### Regional Portfolio Concentration Visualization

Created a horizontal bar Pivot Chart displaying outstanding credit balances across seven geographical regions.

- Sorted regional balances from largest to smallest.
- Displayed outstanding exposure in millions of Turkish lira.
- Highlighted the geographical concentration of the outstanding portfolio.
- Distinguished exposure concentration from credit quality.

### Customer Segment Risk Visualization

Created a clustered column Pivot Chart comparing NPL and PAR 30+ ratios across:

- Retail customers.
- Retail Premium customers.
- SME customers.

Highlighted differences in relative credit quality across customer groups.

### Credit Score Band Visualization

Created a clustered column Pivot Chart comparing NPL and PAR 30+ ratios across valid KKB credit score bands.

- Maintained score-based category ordering.
- Reviewed non-monotonic relationships between credit scores and observed risk indicators.
- Retained independent chart data sources for credit score and origination-year analyses.

### Origination-Year Risk Visualization

Created a clustered column Pivot Chart comparing NPL and PAR 30+ ratios for origination cohorts between 2023 and 2026.

- Maintained chronological ordering.
- Highlighted elevated risk indicators in the 2024 and 2025 cohorts.
- Preserved the point-in-time interpretation of vintage analysis.

### Stress Testing Visualization

Created two separate standard Excel charts using formula-linked Scenario Summary outputs:

- Stressed NPL ratio.
- Stressed nominal collateral coverage ratio.

Visualized Base Case, Moderate Stress, and Severe Stress results using consistent scenario-specific colors.

Maintained the stress testing section independently of Slicer filters because the modeled scenarios represent the entire outstanding portfolio rather than individual filtered segments.

### Slicer Integration

Integrated six dashboard filters:

- Region.
- Credit product.
- Customer segment.
- Branch type.
- Credit score band.
- Loan origination year.

Configured Report Connections across the relevant KPI and chart Pivot Tables.

### Dashboard Validation

- Reconciled the five general portfolio KPI values against the established baseline.
- Verified chart titles and analytical dimensions.
- Corrected a shared Pivot Chart source issue affecting credit score and origination-year visualizations.
- Confirmed that the credit score and origination-year charts displayed separate analytical dimensions.
- Tested synchronized KPI and chart filtering using the Marmara portfolio.
- Confirmed the return to general portfolio values after clearing filters.
- Reviewed the saved stress chart values against the Scenario Summary report.
- Reviewed recorded blank risk values and zero-risk categories.
- Retained minor presentation limitations that did not materially affect financial calculations.

The dashboard contains:

- Five dynamic KPI cards.
- Five interactive portfolio analysis charts.
- Two portfolio-level stress testing charts.
- Six Slicers.

### Dashboard Limitations

- The stress testing section represents the full portfolio and does not recalculate for selected dashboard segments.
- Scenario Summary remains a static reporting output.
- Some Pivot Chart values may appear blank when the underlying calculation returns no value.
- Blank ratios require interpretation against the underlying exposure and numerator values.
- Minor visual improvements were excluded from the final scope when they did not affect financial accuracy.
- Exhaustive testing of every possible Slicer combination was not performed.

Completed the dashboard within the defined analytical and reporting scope.

---

## [2026-11-28] — Management Reporting and Financial Interpretation

### Module 8 — Credit Risk Portfolio Assessment

### Work Completed

Prepared an eight-page English-language management report based on the completed Excel credit risk analysis.

Translated technical analytical outputs into management-oriented financial findings, risk implications, and proposed monitoring actions.

The report was prepared in Word and PDF formats.

### Report Deliverables

- `Credit_Risk_Management_Report.docx`
- `Credit_Risk_Management_Report.pdf`

### Report Structure

1. Cover Page
2. Executive Summary
3. Portfolio Overview and Asset Quality
4. Concentration Risk
5. Credit Score and Vintage Analysis
6. Stress Testing and Sensitivity Analysis
7. Management Recommendations
8. Data Quality and Model Limitations

### Executive Summary

Consolidated key findings concerning:

- Outstanding portfolio size.
- Current asset quality.
- Product and customer segment risk.
- Geographical exposure concentration.
- Credit score performance.
- Origination-year performance.
- Portfolio vulnerability under hypothetical stress conditions.

### Portfolio Overview and Asset Quality

- Presented portfolio balance and loan population statistics.
- Evaluated NPL, PAR 30+, PAR 90+, and IFRS 9 stage indicators.
- Distinguished operational follow-up classifications from delinquency thresholds.
- Discussed nominal collateral coverage and its interpretation.
- Identified classification discrepancies requiring further reconciliation.

### Concentration Risk Assessment

- Evaluated product-level and geographical exposure concentration.
- Compared absolute NPL contributions with relative risk ratios.
- Identified the financial significance of personal and vehicle loan exposures.
- Highlighted elevated relative risk within the SME segment.
- Reviewed unsecured exposure concentrations and regional risk differences.

### Credit Score and Vintage Assessment

- Evaluated the relationship between credit score bands and observed portfolio performance.
- Discussed the absence of a monotonic risk pattern across credit score bands.
- Identified elevated delinquency within the 2024 and 2025 origination cohorts.
- Documented the limitations of comparing cohorts with different seasoning periods.
- Distinguished descriptive risk analysis from predictive model validation.

### Stress Testing and Sensitivity Assessment

- Presented the financial impact of Base Case, Moderate Stress, and Severe Stress assumptions.
- Evaluated the deterioration of NPL ratios and nominal collateral coverage.
- Incorporated the two-variable NPL sensitivity matrix.
- Compared the relative financial effects of the two migration assumptions.
- Documented the illustrative and conditional nature of the stress model.

### Management Recommendations

Developed proposed risk management actions covering:

- Prioritization of non-NPL delinquent credit exposures.
- Enhanced monitoring of SME and personal loan portfolios.
- Review of high-delinquency product groups, including overdraft accounts.
- Monitoring of regional and unsecured exposure concentrations.
- Targeted review of elevated-risk origination cohorts and credit score bands.
- Reconciliation of unresolved credit status, IFRS 9 classification, and financial data exceptions.

Proposed monitoring routines for delinquency migration, collection performance, exposure concentration, and stress scenario outcomes.

Distinguished proposed management actions from existing institutional policies.

### Data Quality and Model Limitations

Documented:

- The synthetic nature of the underlying dataset.
- The preservation of original source records.
- Outstanding data quality and reconciliation exceptions.
- Differences between operational NPL classifications and raw IFRS 9 stages.
- Missing and invalid credit score information.
- Point-in-time vintage analysis limitations.
- Hypothetical and uncalibrated stress assumptions.
- The absence of regulatory ECL, default probability, recovery, and capital adequacy modeling.
- The static nature of Scenario Summary outputs.
- The independent scope of dashboard stress testing charts.
- The distinction between nominal collateral coverage and realized recoverability.

Included references to the relevant Excel analytical worksheets throughout the report.

### Reporting Validation

- Used the recorded results from the final analytical workbook.
- Reconciled key management report figures with the established portfolio baseline and scenario outputs.
- Maintained consistent reporting definitions and reference dates.
- Applied presentation rounding without modifying the underlying financial data.
- Distinguished verified recorded outputs from assumptions and proposed management recommendations.

The management report was prepared as an analytical case study rather than an audited financial statement or regulatory risk submission.

---

## [2026-11-28] — Analytical Project Milestone

### Completed Modules

- Module 1 — Data Understanding and Business Context
- Module 2 — Data Quality and Power Query Transformation
- Module 3 — Conditional Calculations and Lookup Functions
- Module 4 — Credit Portfolio Risk Measurement
- Module 5 — Pivot Tables, Power Pivot and DAX
- Module 6 — Scenario Analysis, Stress Testing and Sensitivity Analysis
- Module 7 — Interactive Dashboard and Data Visualization
- Module 8 — Management Reporting and Financial Interpretation

### Final Analytical Deliverables

- Preserved raw synthetic banking datasets.
- Cleaned and validated data outputs.
- Credit-level analytical dataset.
- Application, product, regional, customer segment, and delinquency analyses.
- Portfolio-level credit risk indicators.
- IFRS 9 stage and collateral coverage assessments.
- Credit score and origination-year risk analyses.
- Power Pivot Data Model and reusable DAX measures.
- Dynamic multidimensional Pivot Table reports.
- Three illustrative stress scenarios.
- A 36-combination NPL sensitivity matrix.
- An interactive credit risk dashboard.
- A professional English-language management report in Word and PDF formats.

### Project Scope and Completion Status

All eight analytical modules have been completed within the defined project scope.

The project demonstrates an end-to-end analytical workflow covering data quality assessment, data transformation, financial analysis, credit risk measurement, scenario modeling, interactive reporting, and management-oriented interpretation.

Remaining activities are limited to repository documentation, final file organization, version control, and portfolio presentation.

No additional analytical modules are required for the current project scope.
