# Healthcare Data Cleaning & Hospital Optimization (Medium)

A step-by-step data cleaning, quality auditing, privacy-preserving masking, and operational analysis workflow for medium-scale hospital datasets (`patients_medium.csv` and `admissions_medium.csv`).

## Repository Structure

- `admissions_medium_clean_masked.csv` — Analytics-ready export excluding negative bills and reversed date ranges, with partial PII masking applied (`full_name`, `phone`, `email`, `date_of_birth`).
- `notebookd857af2579.ipynb` — Full Kaggle notebook containing the cleaning, auditing, feature engineering, and reporting steps.
- `.gitignore` — Repository ignore rules (ensure `*_audit.csv` is excluded so raw PII never enters public history).

## Cleaning & Engineering Pipeline

1. **Deduplication:** Removed 39 exact duplicate rows from `admissions_medium.csv` (1,339 -> 1,300).
2. **Categorical Standardization:** Normalized `gender` (401 Female, 399 Male), `insurance_provider` (preserving 72 missing values), and `department` into 7 hospital units.
3. **Financial Parsing:** Stripped currency text/symbols/commas, converted `bill_amount` to numeric (37 missing), and flagged 20 negative bills.
4. **Date & LOS Auditing:** Parsed mixed date formats without losing valid records, flagged 20 reversed ranges, and computed `los_days` (median 2.0 days on valid records).
5. **Relational Merge:** Left-joined admissions with cleaned patient attributes on `patient_id`.
6. **Age & Cohorting:** Fixed 48 two-digit birth years parsed past 2026 (`pd.DateOffset(years=100)`) and created `age` and `age_group` brackets.
7. **PII Governance:** Applied partial masking before exporting the public/reporting dataset while keeping raw records isolated in the audit copy.

## Key Findings & Next Steps

- **High-impact units:** General Surgery (highest positive bill total and average LOS), Pediatrics (highest admission count), and Neurology (highest median positive bill).
- **Data-entry fixes:** Add front-end constraints for dates and billing amounts, and reconcile missing payer records.

## Author

ELATAIA AWADELKARIM ELATAIA — Computer Science & Data Science
