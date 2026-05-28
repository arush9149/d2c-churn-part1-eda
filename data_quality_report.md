# Data Quality Report

## Overview
The datasets were inspected for missing values, duplicate records, key consistency, date columns, and potential modeling risks.

## Findings

### Missing Values
Some datasets contain missing values in selected columns. These may require treatment before modeling or advanced analysis.

### Duplicate Records
Duplicate-row checks were performed across all datasets. Duplicate-like behaviour should be investigated carefully for transactional tables such as orders and support tickets.

### Join/Key Consistency
Customer relationships across datasets were verified using customer_id. Most datasets appear aligned at customer level, while transactional datasets contain multiple records per customer.

### Date Consistency
Date columns were identified for future time-aware analysis. Care must be taken to ensure that future information is not used for model features.

### Leakage Risks
The churn_next_60d column in the modeling snapshot represents the target variable and must not be used as an input feature during model training.

### Outlier Considerations
Monetary values, discount percentages, and customer activity variables may contain outliers that could influence downstream modeling and segmentation tasks.

## Recommendations
- Handle missing values appropriately before modeling.
- Monitor outliers in monetary and behavioural variables.
- Prevent target leakage by excluding future information from features.
- Validate joins carefully when combining customer-level and transactional datasets.