# D2C Customer Churn Intelligence — Part 1: Data Audit, EDA & Business Understanding

## Project Overview

This project focuses on understanding customer churn behaviour for a D2C personal-care brand. The analysis includes data auditing, exploratory data analysis (EDA), churn-risk hypothesis generation, and business interpretation.

The goal of this part is to identify important behavioural patterns and potential churn-risk indicators before building machine-learning models or retention systems.

---

## Repository Contents

- `eda_audit.ipynb` → Full exploratory analysis notebook
- `data_quality_report.md` → Summary of data-quality findings
- `business_memo.md` → Business-facing retention investigation memo
- `requirements.txt` → Required Python libraries

---

## Datasets Used

The analysis uses the provided project datasets, including:

- customers.csv
- orders.csv
- support_tickets.csv
- web_events_snapshot.csv
- intervention_history.csv
- churn_labels.csv
- rfm_modeling_snapshot.csv

---

## Key Analysis Areas

- Data quality assessment
- Missing value analysis
- Duplicate and join validation
- Churn distribution analysis
- Customer behavioural analysis
- Loyalty and engagement analysis
- Support-ticket behaviour
- Churn-risk hypothesis generation

---

## How to Run

### 1. Install dependencies

```bash
pip install -r requirements.txt

2. Open the notebook

Run:

jupyter notebook

Then open:

eda_audit.ipynb