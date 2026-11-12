\# Changelog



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




## [2026-11-11] — Application Data: Initial Power Query Cleaning

### Work Completed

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

### Findings

- 13 applications were correctly classified as pending with missing decision dates.
- 6 applications had decision dates earlier than their application dates and were flagged for review.
- 1,161 records passed the date consistency check.

### Data Integrity Approach

- Original source columns were retained.
- Suspicious dates and amounts were flagged rather than automatically corrected.
- No missing values were filled using estimated amounts.
- Cross-table reference integrity checks have not yet been completed.

# [2026-11-13]

The credit table (`Krediler`) was imported into Power Query for data quality checks, cleaning, and cross-table validation.

## Completed Checks and Transformations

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

## Findings

- 7 branch-code formatting inconsistencies were corrected.
- 4 interest rates required scale correction; 2 zero rates were set aside as null.
- 5 missing credit statuses were populated in the cleaned column.
- 4 IFRS 9 stage inconsistencies were flagged for review.
- 3 loans had disbursed amounts at least 5 times higher than their corresponding requested amounts.
- 6 loans had current principal balances higher than their original disbursed amounts.
- 1 loan had a positive overdue amount despite having zero current days past due.
- 3 loans were linked to applications with a rejected decision status.
- All customer references in the credit table matched records in `Musteriler_v2`.

## Data Integrity Approach

- Original source columns were retained.
- Cleaned values were stored in separate columns where appropriate.
- Suspicious amounts and IFRS 9 inconsistencies were flagged rather than automatically corrected.
- No financial values were adjusted based on assumptions.
- Cross-table checks were performed without flattening the original data structure.


