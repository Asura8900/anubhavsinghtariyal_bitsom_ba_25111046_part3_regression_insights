# Part 3: Regression Insights — Retail Chain Sales Analysis

## Business Problem Summary

The leadership team of a retail chain wants to understand what factors drive monthly sales performance across stores. They are evaluating potential actions including: increasing marketing spend, improving inventory availability, changing discounting strategy, reallocating staff, and prioritising certain store types or regions.

This project uses regression analysis to identify which factors are most strongly associated with monthly sales and provides a data-driven business recommendation.

---

## Dataset Description

**File:** `data/business_regression_data.xlsx`  
**Observations:** 320 store-month records  
**Time Period:** January 2025 – April 2025  
**Stores:** Multiple stores across 4 regions and 4 store types

### Variables

| Variable | Type | Role | Notes |
|---|---|---|---|
| `store_id` | Categorical (ID) | Identifier | Not used in regression |
| `month` | Date | Identifier | Not used in regression |
| `region` | Categorical | Independent (dummy) | 4 values: East, North, South, West |
| `store_type` | Categorical | Independent (dummy) | 4 values: Residential, Mall, High Street, Airport |
| `marketing_spend` | Numerical | Independent | Monthly marketing expenditure ($) |
| `footfall` | Numerical | Independent | Number of customer visits per month |
| `avg_discount_pct` | Numerical | Independent | Average discount percentage applied |
| `staff_count` | Numerical | Independent (not used in final model) | Number of staff |
| `inventory_availability_pct` | Numerical | Independent | % of products in stock |
| `competitor_distance_km` | Numerical | Independent (not used in final model) | Distance to nearest competitor |
| `holiday_flag` | Binary | Independent (not used in final model) | 1 if month includes public holiday |
| `customer_rating` | Numerical | Independent (not used in final model) | Average customer satisfaction rating |
| `monthly_sales` | Numerical | **Dependent Variable** | Monthly revenue ($) — TARGET |
| `monthly_profit` | Numerical | Not used | Excluded to avoid leakage |

### Data Cleaning
- `competitor_distance_km`: 6 missing values → imputed with median
- `customer_rating`: 8 missing values → imputed with median
- No other missing values in key regression variables

---

## Regression Approach

### Models Built

| Model | Type | Independent Variables | R-Squared |
|---|---|---|---|
| Model 1 | Simple Linear | marketing_spend | 0.1672 |
| Model 2 | Simple Linear | footfall | 0.7363 |
| Model 3 | Multiple Linear | marketing_spend, footfall, inventory_availability_pct, avg_discount_pct, store_type dummies | **0.8214** |

### Final Model Selected: Model 3 (Multiple Regression)
Reason: Highest explanatory power (82.1% R²), statistically robust predictors, and most actionable for business decision-making.

---

## Dummy Variable Approach

Two categorical variables were encoded as dummy variables using binary (0/1) indicators:

### `store_type` — Reference Category: Residential
| Dummy | Meaning |
|---|---|
| `store_Mall` | 1 if Mall, 0 otherwise |
| `store_HighStreet` | 1 if High Street, 0 otherwise |
| `store_Airport` | 1 if Airport, 0 otherwise |

### `region` — Reference Category: East
Dummy variables created but not included in the final multiple regression model (store_type already captures significant location-based variance without adding redundancy).

The reference category (Residential / East) is the baseline against which dummy coefficients are measured. Omitting one category avoids the dummy variable trap (perfect multicollinearity).

---

## Model Comparison Summary

| Model | R-Squared | Key Insight |
|---|---|---|
| Simple: Marketing Spend | 0.1672 | Marketing matters but explains only 17% of variance |
| Simple: Footfall | 0.7363 | Footfall is the dominant single predictor |
| Multiple Regression | **0.8214** | Best model — 82% of sales variance explained |

The multiple regression model is the recommended tool for business decision-making.

---

## Business Recommendation

1. **Footfall is paramount** — drive customer traffic through location decisions, events, and local marketing
2. **Inventory availability** — each 1% improvement adds ~$3,001 in monthly sales; prioritise supply chain reliability
3. **Marketing spend** — positive ROI confirmed; maintain or increase strategically
4. **Airport and Mall formats** outperform Residential stores by $28k–$38k/month; expand selectively
5. **Discounting** — not statistically significant in this model; do not rely on discounting as a primary sales lever
6. **West Region** — investigate structural underperformance relative to model predictions

---

## Assumptions and Limitations

- Linear relationships assumed between predictors and monthly sales
- Only 4 months of data — seasonal and annual trends not captured
- Regression shows association, not causation — business experiments needed to confirm causal mechanisms
- Residual errors are larger for the West region and certain store types, suggesting the pooled model may not capture all sub-segment dynamics
- Staff count, competitor distance, holiday flag, and customer rating were excluded from the final model due to lower predictive contribution and correlation with included variables

---

## Screenshots Included

| File | Contents |
|---|---|
| `screenshots/simple_regression_output.png` | Simple regression results (footfall model) |
| `screenshots/multiple_regression_output.png` | Multiple regression coefficient table |
| `screenshots/residuals_preview.png` | Predicted values and residuals table |
| `screenshots/model_comparison_preview.png` | Model comparison summary table |
