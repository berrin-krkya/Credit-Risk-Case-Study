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

