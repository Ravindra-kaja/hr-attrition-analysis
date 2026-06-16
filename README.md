# HR Employee Attrition Analysis

## Overview
End-to-end analysis of employee attrition using SQL, Python, and Power BI to identify
the key drivers behind a ~23% annual attrition rate and flag at-risk employee segments
for HR to act on proactively.

## Tools Used
- **SQL** — data aggregation, window functions, CTEs
- **Python** (pandas, seaborn, scikit-learn) — EDA, visualization, logistic regression
- **Power BI** — interactive dashboard
- **Excel** — initial pivot table exploration

## Dataset
1,470 employee records (modeled on the IBM HR Analytics dataset structure) covering
demographics, compensation, satisfaction scores, and tenure. See `HR_Attrition_Data.csv`.

## Key Findings
- Overall attrition rate: 23.06%
- OverTime was the single strongest driver of attrition
- Low Job Satisfaction and poor Work-Life Balance were the next biggest factors
- Department alone did not explain attrition — role conditions did

## Repo Structure
- `HR_Attrition_Data.csv` — raw dataset
- `HR_Attrition_SQL_Queries.sql` — 12 SQL queries (GROUP BY, window functions, CTEs)
- `HR_Attrition_Python_EDA.py` — Python EDA, visualizations, and predictive model
- `HR_Attrition_Summary_for_PowerBI.csv` — aggregated data feeding the dashboard
- `/charts` — exported visualizations
- `dashboard_screenshot.png` — Power BI dashboard preview

## Power BI Dashboard
*(add a screenshot here once you've built it, plus a one-line description of what it shows)*

## How to Run
1. Load `HR_Attrition_Data.csv` into MySQL/PostgreSQL and run `HR_Attrition_SQL_Queries.sql`
2. Run `HR_Attrition_Python_EDA.py` (requires pandas, seaborn, scikit-learn)
3. Open `HR_Attrition_Summary_for_PowerBI.csv` in Power BI to rebuild the dashboard
