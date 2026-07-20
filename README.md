# Telecom Customer Churn Analysis

Customer churn analysis project using **SQL**, **Excel**, and **Power BI** — built to identify which customer segments were driving churn, and validated by reproducing the same finding independently in three different tools.

## Summary

Overall churn sat around 10%, but that average hid two distinct high-risk segments:
- **Family Plan customers in the North region** churn at **17%** — nearly double the baseline
- **Postpaid Premium customers in the West region** churn at **31%** — the single worst segment in the dataset

Looking at region alone was misleading — churn by region *combined* with plan type revealed these were two separate, unrelated problems, not one.

Full write-up: [Telecom_Churn_Analysis_Portfolio_Project.md](./Telecom_Churn_Analysis_Portfolio_Project.md)

## What's in this repo

| File | Description |
|---|---|
| `Telecom_Churn_Analysis_Portfolio_Project.md` | Full analysis write-up — problem, approach, findings, recommendation |
| `telecom_powerbi_data.csv` | Cleaned dataset used for the Power BI dashboard |
| `BA_Excel_Practice.xlsx` | Excel workbook with pivot tables, XLOOKUP/INDEX-MATCH, and pivot charts |

## Tools & Techniques

- **SQL** — JOINs, GROUP BY, CASE statements, aggregate functions
- **Excel** — Pivot Tables, % of Row Total, XLOOKUP / INDEX-MATCH, Pivot Charts
- **Power BI** — DAX measures (DIVIDE, CALCULATE, COUNTROWS), Matrix visuals

## Author

**Sripathi Vaishnav**
