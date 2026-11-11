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


