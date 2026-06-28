# Residual Analysis — Multiple Regression Model

## Overview

Residuals are calculated as:  
**Residual = Actual Monthly Sales − Predicted Monthly Sales**

A positive residual means the store outperformed what the model predicted.  
A negative residual means the store underperformed relative to expectations.

The multiple regression model (Model 3) is used as the basis for all residual calculations.

---

## Top 5 Largest Positive Residuals (Model Under-Predicted)

These stores performed significantly *better* than the model expected, given their marketing spend, footfall, inventory levels, and store type.

| Store ID | Month | Store Type | Region | Actual Sales ($) | Predicted Sales ($) | Residual ($) |
|---|---|---|---|---|---|---|
| STR-1030 | 2025-02 | Residential | West | 820,519.04 | 714,619.59 | **+105,899.45** |
| STR-1073 | 2025-03 | Residential | East | 813,316.71 | 713,693.30 | **+99,623.41** |
| STR-1032 | 2025-01 | High Street | South | 914,544.17 | 815,772.73 | **+98,771.44** |
| STR-1050 | 2025-04 | Residential | North | 735,786.64 | 638,540.15 | **+97,246.49** |
| STR-1028 | 2025-04 | Mall | East | 713,611.16 | 618,465.84 | **+95,145.32** |

### Business Interpretation of Positive Residuals

These stores are outperforming what their observable inputs suggest. Possible explanations include:

- **Unmeasured local advantages:** The stores may benefit from proximity to complementary businesses, public transport hubs, new residential developments, or tourism hotspots not captured in the dataset.
- **Strong store management:** Manager quality, in-store experience, or staff training may be boosting conversion rates beyond what footfall alone predicts.
- **Special events or promotions:** One-off local events, sports fixtures, or community activities may have driven unusually high traffic during these specific months.
- **Loyal customer base:** High repeat purchase rates or strong loyalty programme engagement could push per-visit spend above the average assumed in the model.
- **Seasonal or calendar effects:** Three of the five top positive residuals occur in Q1 (Jan–Mar), suggesting the model may not fully capture post-holiday or early-year spending patterns.

**Business Action:** These stores should be studied as performance exemplars. Understanding what they do differently could generate transferable best practices for underperforming stores.

---

## Top 5 Largest Negative Residuals (Model Over-Predicted)

These stores performed significantly *worse* than the model expected.

| Store ID | Month | Store Type | Region | Actual Sales ($) | Predicted Sales ($) | Residual ($) |
|---|---|---|---|---|---|---|
| STR-1017 | 2025-03 | High Street | West | 685,379.08 | 844,620.31 | **−159,241.23** |
| STR-1023 | 2025-02 | Mall | South | 627,171.90 | 755,437.16 | **−128,265.26** |
| STR-1012 | 2025-01 | Residential | West | 595,467.60 | 716,546.49 | **−121,078.89** |
| STR-1007 | 2025-02 | Mall | West | 800,451.94 | 900,272.48 | **−99,820.54** |
| STR-1009 | 2025-01 | Residential | North | 641,865.03 | 740,315.35 | **−98,450.32** |

### Business Interpretation of Negative Residuals

These stores underperformed given their inputs. Possible explanations include:

- **Competitor proximity:** Despite having good footfall, nearby competitors may be capturing a share of spend. The model controls for competitor distance on average but may not reflect the quality or brand strength of competitors.
- **Operational disruptions:** Stock-outs, refits, staffing shortages, or store closures for part of the month could depress sales without appearing in the recorded inventory availability figures.
- **Poor conversion rate:** Some stores may be receiving footfall but failing to convert visitors to buyers — a quality issue (layout, service, pricing) not captured in the predictors.
- **West region over-prediction:** Three of the five worst-performing residuals are in the West region. This may indicate a regional factor (economic conditions, competition density, or local demographics) that the model does not adequately account for.
- **Calendar effects:** Two of the five occur in January — a month that may follow a post-Christmas sales dip that the model's current variables do not capture.

**Business Action:** These stores should be reviewed for operational or competitive issues. The West region pattern in particular warrants a targeted regional audit.

---

## Assessment of Model Bias by Store Type

| Store Type | Avg Residual | Pattern |
|---|---|---|
| Residential | Mixed | Appears in both top positive and top negative lists — high variance |
| Mall | Slightly negative | Two of five worst under-performers are Mall stores; may face higher competition |
| High Street | Large extremes | Widest residual spread; highly variable performance |
| Airport | Not present | Insufficient observations in extreme residuals to draw conclusions |

### Under-Prediction vs. Over-Prediction

- The model **under-predicts** for some Residential stores that punch above their weight — suggesting unmeasured quality or local factors.
- The model **over-predicts** most severely in the West region and for Mall stores in the South — suggesting these sub-segments may face structural headwinds not captured in the predictors.

---

## Conclusion

Residual analysis reveals that while the model explains 82% of sales variance, meaningful gaps remain. The largest prediction errors cluster around specific regions (West) and store types (Mall, High Street), pointing to sub-segment dynamics that a single pooled model cannot fully capture. A stratified model by region or store type could reduce prediction error further, but would require larger sub-group samples.
