# Data Quality Report

## Dataset Overview
- Customers: 2400 records
- Orders: 10009 records
- Support Tickets: 1921 records
- Web Events: 2400 records

## Missing Values
### customers.csv
- loyalty_tier: 1386 missing values
- skin_type: 401 missing values

### orders.csv
- rating: 80 missing values

## Duplicate-like Records
- Found 12 order records containing '_DUP' in order_id.

## Outliers
- gross_amount ranges from ₹149 to ₹24,789.
- Several high-value outliers were detected.

## Data Consistency
- customer_id is consistent across datasets.
- Date fields were converted to datetime format before analysis.

## Leakage Risk
- Orders after 2025-09-30 should not be used as model features.
- Post-snapshot information can cause data leakage in churn prediction.
