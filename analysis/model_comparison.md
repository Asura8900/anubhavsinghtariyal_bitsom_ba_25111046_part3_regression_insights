# Model Comparison — Retail Chain Sales Regression

## Overview

Three regression models were developed to explain monthly sales variation across 320 store-month observations. This document compares all models systematically.

---

## Model Summary Table

| Item | Model 1 — Simple (Marketing) | Model 2 — Simple (Footfall) | Model 3 — Multiple Regression |
|---|---|---|---|
| **Model Name** | Simple: Marketing Spend | Simple: Footfall | Multiple Regression |
| **Dependent Variable** | monthly_sales | monthly_sales | monthly_sales |
| **Independent Variables** | marketing_spend | footfall | marketing_spend, footfall, inventory_availability_pct, avg_discount_pct, store_Mall, store_HighStreet, store_Airport |
| **R-Squared** | 0.1672 | 0.7363 | **0.8214** |
| **Adjusted R-Squared** | N/A | N/A | **0.8174** |
| **Significant Variables** | marketing_spend (p<0.001) | footfall (p<0.001) | marketing_spend, footfall, inventory_availability_pct, store_Mall, store_HighStreet, store_Airport |
| **Non-Significant Variables** | — | — | avg_discount_pct (p=0.110) |

---

## Explanatory Power (R-Squared)

- **Model 1** (R² = 0.167): Marketing spend alone explains only 16.7% of monthly sales variance. This is statistically significant but leaves 83.3% unexplained. Marketing is a contributing factor, not the primary driver.
- **Model 2** (R² = 0.736): Footfall is a strong standalone predictor, explaining 73.6% of sales variance. This is the most powerful single-variable predictor in the dataset.
- **Model 3** (R² = 0.821): The multiple regression model explains 82.1% of monthly sales variance — a substantial improvement. Adding inventory, discounting strategy, and store type to footfall and marketing meaningfully increases model accuracy.

---

## Significant Variables

| Model | Variable | Coefficient | P-Value | Useful? |
|---|---|---|---|---|
| Model 1 | marketing_spend | +2.1296 | <0.001 | YES — positive, significant |
| Model 2 | footfall | +35.678 | <0.001 | YES — strong, significant |
| Model 3 | marketing_spend | +1.1655 | <0.001 | YES |
| Model 3 | footfall | +33.664 | <0.001 | YES — dominant predictor |
| Model 3 | inventory_availability_pct | +3,001.20 | <0.001 | YES — operational lever |
| Model 3 | store_Mall | +28,009 | <0.001 | YES — structural advantage |
| Model 3 | store_HighStreet | +16,576 | 0.007 | YES — moderate advantage |
| Model 3 | store_Airport | +38,482 | <0.001 | YES — highest premium |
| Model 3 | avg_discount_pct | -58,921 | 0.110 | NO — not statistically significant |

---

## Business Usefulness

### Model 1 — Marketing Spend
**Usefulness:** Limited as a standalone tool, but provides a quick signal for marketing ROI. The coefficient of ~$2.13 revenue per $1 marketing spend gives a crude return metric. However, it cannot control for footfall, store type, or other confounders — making it unreliable for budget decisions in isolation.

### Model 2 — Footfall
**Usefulness:** High value for operational and store-format planning. Knowing that each additional visitor translates to ~$35.68 in sales allows the business to estimate the revenue impact of location decisions, promotional events, and traffic campaigns. Suitable for capacity planning and forecasting.

### Model 3 — Multiple Regression
**Usefulness:** Highest business value. Enables multi-dimensional analysis of what drives sales — covering traffic (footfall), spend (marketing), operations (inventory), and store mix (type). Leadership can use this model to:
- Prioritise inventory replenishment
- Estimate the revenue impact of marketing increases
- Compare store formats for investment or closure decisions
- Plan capacity and traffic campaigns

---

## Limitations

| Model | Limitation |
|---|---|
| Model 1 | Ignores footfall and store-level characteristics — severely underfits the data |
| Model 2 | Captures most of the variance but cannot explain *what drives footfall* |
| Model 3 | avg_discount_pct is not significant; model assumes linear relationships; does not capture seasonality, competitor activity, or economic conditions |
| All Models | Regression shows association, not causation — a spike in sales due to a local event would inflate residuals without the model accounting for it |

---

## Conclusion

**Model 3 (Multiple Regression) is the recommended model** for business decision-making. It provides the best balance of explanatory power, statistical reliability, and actionable insight. Models 1 and 2 are useful for communicating specific driver relationships but are insufficient for strategic planning on their own.
