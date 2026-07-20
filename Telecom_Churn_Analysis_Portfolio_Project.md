# Telecom Customer Churn Analysis
**Sripathi Vaishnav** · SQL · Excel · Power BI

---

## Problem

The business wanted to understand where customer churn was concentrated, so support and retention resources could be targeted instead of spread evenly across all customers. Overall churn sat at roughly 10%, but a flat average like that doesn't tell anyone where to focus.

## Approach

I worked through the same dataset across three tools, using each to validate and sharpen the previous finding rather than starting over each time:

1. **SQL** — queried raw support and billing records to establish baseline churn rates by plan type, and compared support behavior (CSAT, ticket volume, resolution time) between churned and retained customers.
2. **Excel** — rebuilt the same analysis using pivot tables to cross-tab churn by plan *and* region simultaneously, and used XLOOKUP/INDEX-MATCH to enrich the customer data with plan reference details (category, data cap) pulled from a separate lookup table.
3. **Power BI** — built DAX measures to calculate churn rate cleanly (avoiding a filter-context bug where slicing by the same field a measure filters on inflates the result to 100%), then used a matrix visual to resolve a conflict between two chart-level views of the data.

## Key Findings

**1. Overall churn (~10%) masks two distinct high-risk segments, not one uniform problem.**

**2. Family Plan customers in the North region churn at 17%** — nearly double the company-wide baseline, and the highest rate for that plan across any region.

**3. Postpaid Premium customers in the West region churn at 31%** — the single worst segment in the entire matrix, roughly 3x the overall average.

**4. These two problems are unrelated.** Looking at churn by region alone made West appear to be the worst-performing region overall (15%) — but that number was being driven almost entirely by one plan segment (Postpaid Premium), while Family Plan in West was actually the *healthiest* combination in the data (6%). Only cross-tabbing plan × region together revealed the true picture; either dimension alone gave a misleading answer.

**5. Churned customers show a consistent behavioral pattern**, confirmed identically in both SQL and Excel: ~20% lower CSAT and ~30–37% more support tickets than retained customers — churn correlates with service friction, not random attrition.

## Recommendation

Rather than a broad retention campaign, investigate these two segments specifically:
- **Family Plan / North:** review recent service quality, network performance, or support handling unique to that region
- **Postpaid Premium / West:** check for a competitor offer, pricing mismatch, or service issue specific to premium postpaid customers in that region

Given the small likely sample size behind the 31% figure, the next step before acting on it would be confirming the underlying customer count in that cell — a high rate on a small base needs a different response than the same rate on a large one.

## Tools & Techniques Used

`SQL` — JOINs, GROUP BY, CASE statements, aggregate functions
`Excel` — Pivot Tables, % of Row Total, XLOOKUP / INDEX-MATCH, Pivot Charts
`Power BI` — DAX measures (DIVIDE, CALCULATE, COUNTROWS), Matrix visuals, filter context troubleshooting

---
*This analysis used a synthetic telecom support dataset built to mirror real CRM data, including intentional data-quality issues (duplicate records, missing values, inconsistent text formatting) that were identified and cleaned as part of the analysis.*
