# FitnessHub Subscription Analytics

## Project Overview

This project analyzes FitnessHub's subscription business using Power BI and DAX. The objective is to understand customer retention, forecast subscription revenue, and evaluate customer acquisition cost recovery.

## 1. Customer Cohort and Retention Analysis

| Months since acquisition | Customer retention |
|---|---:|
| 0 | 100% |
| 1 | 85.0% |
| 3 | 50.0% |
| 6 | 43.6% |
| 12 | 35.7% |

The largest visible decline in retention occurs between months 2 and 3. By month 3, only 50% of customers remain active, making the third month a critical period for customer churn. By month 12, retention declines to 35.7%.

FitnessHub should prioritize onboarding, personalized engagement, and retention campaigns before the third month to reduce early customer attrition.

## 2. Revenue Forecast

A 12-month subscription revenue forecast was created in Power BI using a 12-point seasonal period and a 95% confidence interval.

The forecast indicates an overall upward revenue trend, with monthly revenue projected to reach approximately 300,000–350,000 toward the end of the forecast period. The chart suggests roughly 3.2 million in total forecast revenue over 12 months, based on a visual estimate rather than exported forecast values.

The forecast shows a possible year-end peak followed by a decline, consistent with a seasonal pattern. However, annual seasonality was specified in the forecast settings, and the available historical data does not independently establish a recurring seasonal effect. The widening confidence interval indicates increasing uncertainty over the forecast horizon.

## 3. Customer Acquisition Cost (CAC) vs. Lifetime Value (LTV)

Cumulative observed customer revenue was compared with total acquisition costs for the 2024 and 2025 customer cohorts.

| Customer cohort | Total CAC | Cumulative revenue at recovery | Recovery point |
|---|---:|---:|---|
| 2024 | 501,536.80 | 505,199 | Month 4 |
| 2025 | 1,162,459.11 | 1,208,333 | Month 6 |

The 2024 cohort recovers its acquisition costs at month 4, while the 2025 cohort reaches recovery at month 6. This indicates that the 2025 cohort takes approximately two additional months to recover acquisition spending.

These results measure revenue-based CAC recovery, not profit-based payback, because the cumulative LTV measure uses revenue rather than gross profit. Months are indexed from month 0, the acquisition month.

## Business Recommendations

- Focus retention initiatives on the first three months of the customer lifecycle.
- Use the revenue forecast and its uncertainty range for budgeting and planning.
- Investigate the longer acquisition cost recovery period for the 2025 cohort by acquisition channel and subscription plan.
- Monitor customer retention and acquisition efficiency regularly.

## Tools and Techniques

- Microsoft Power BI
- DAX measures and calculated columns
- Customer cohort analysis and retention heatmaps
- Time-series revenue forecasting
- Cumulative revenue and CAC recovery analysis
- Interactive cohort-year filtering
