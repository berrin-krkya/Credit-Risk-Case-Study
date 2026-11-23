## CHANGELOG

## [2026-11-24] — Payment History Data: Power Query Cleaning

### Completed Checks and Transformations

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
