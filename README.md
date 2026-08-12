# Bank Loan Portfolio & Credit Risk Dashboard

An end-to-end credit risk analysis project using **Excel** for data cleaning/preparation and **Tableau Public** for interactive visualization, built on real LendingClub loan data (2007–2011).

**[View Live Dashboard on Tableau Public](https://public.tableau.com/app/profile/anchita.bose/viz/loan_analytics/Dashboard1)**

---

## Overview

This project analyzes ~39,700 personal loans to identify which borrower and loan characteristics best predict default. It compares three risk signals — **LendingClub's own credit grade**, **Debt-to-Income ratio (DTI)**, and **Loan-to-Income ratio (LTI)** — to determine which one is the strongest indicator of default risk, then extends the analysis across loan purpose, time, and geography.

## Dataset

- **Source:** LendingClub Loan Dataset, 2007–2011 (Kaggle)
- **Size:** 39,717 rows, trimmed from 141 original columns to ~27 relevant fields
- **Grain:** One row per originated loan

## Tools & Workflow

| Stage | Tool | Purpose |
|---|---|---|
| Data cleaning & QA | Excel | Column trimming, duplicate/blank checks, TRIM, calculated fields, conditional formatting, data validation |
| Risk metric design | Excel | Built `risk_bucket`, `dti_risk`, `loan_to_income`, `lti_risk` columns using nested IF logic and Excel Tables |
| Exploratory analysis | Excel Pivot Tables | Cross-tabbed each risk metric against loan outcome to compare predictive strength |
| Dashboard build | Tableau Public | Connected to the cleaned Excel Table; built calculated fields, KPI cards, comparison charts, trend line, and choropleth map |

This split reflects a standard real-world analyst workflow: raw exports are cleaned and QA'd in Excel before being handed off to a dedicated BI tool for visualization.

## Data Cleaning Steps (Excel)

1. Trimmed 141 columns down to ~27 relevant fields (loan terms, borrower profile, credit indicators, outcome)
2. Converted the dataset into an Excel Table for structured, auto-filling formulas
3. Verified zero duplicate loan IDs and zero blanks in all key analysis columns
4. Built a `risk_bucket` column classifying each loan as **Default** (Charged Off), **Good** (Fully Paid), or **In Progress** (Current)
5. Calculated `dti_risk` and `lti_risk` tiers (Low/Medium/High) using data-driven cutoffs based on each field's actual distribution, not arbitrary thresholds
6. Validated findings using Pivot Tables before rebuilding the same logic in Tableau

## Key Findings

**1. Credit grade is by far the strongest predictor of default.**
Default rate rises from **5.97%** (Grade A) to **31.96%** (Grade G) — a 26-point spread.

**2. Loan-to-Income ratio is a moderate secondary signal.**
Default rate ranges from **11.15%** (Low LTI) to **19.78%** (High LTI) — roughly 2.3x more predictive than DTI alone.

**3. DTI alone is a weak predictor.**
Default rate only moves from **12.32%** (Low DTI) to **16.08%** (High DTI) — a modest 3.8-point spread, suggesting existing debt burden matters far less than the size of the new loan relative to income.

**4. Small business loans carry the highest default rate by purpose (~27%)**, notably higher than any other loan category.

**5. Default rate dropped from ~18% in the earliest loans to ~13% by 2011**, spanning the 2008 financial crisis window.

**6. Geographic default rates should be read with caution** — some states (e.g., Nebraska, n=5 loans) show extreme rates purely due to small sample size, not genuine regional risk.

## Dashboard Contents

- 4 KPI summary cards: Total Loans, Overall Default Rate, Total Defaults, Average Loan Amount
- Default Rate by Grade, DTI Risk, and LTI Risk (matched axis scales for direct visual comparison)
- Default Rate by Loan Purpose (ranked)
- Default Rate Trend Over Time (2007–2011)
- Default Rate by State (choropleth map)

## Repository Structure

```
├── data/
│   └── loan_data_cleaned.xlsx      # Cleaned dataset with calculated risk columns
├── dashboard/
│   └── credit_risk_dashboard.twbx  # Tableau workbook
├── README.md
```

## Author

**Anchita Bose**
[LinkedIn](https://www.linkedin.com/in/anchita-bose-46059b246/) · [GitHub](https://github.com/anchitabose)
