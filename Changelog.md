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


## [2026-11-24] — Overdue Payments Data: Power Query Cleaning

### Work Completed

- Completed data quality checks, including data types, trimming, and uniqueness validation.
- Recalculated overdue days and created validation columns for overdue categories and collection team assignments.
- Identified and flagged zero-day overdue records as business-rule exceptions.
- Evaluated overdue collection statuses and null values.
- Performed cross-table reconciliation with loan, customer, and payment history datasets.
- Verified loan, customer, and installment references.
- Reconciled overdue amounts and collection dates with payment history records.

