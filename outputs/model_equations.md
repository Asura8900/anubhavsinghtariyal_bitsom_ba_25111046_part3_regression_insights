# Model Equations — Retail Chain Sales Regression

## Dummy Variable Approach

### Categorical Variables Encoded

Two categorical variables were converted to dummy (binary indicator) variables:

#### 1. `store_type` (4 categories)
| Category | Dummy Variable | Reference? |
|---|---|---|
| Residential | *(omitted)* | **YES — Reference Category** |
| Mall | `store_Mall` | No |
| High Street | `store_HighStreet` | No |
| Airport | `store_Airport` | No |

**Reference category:** `Residential`  
**Reason:** Residential is the most common store type in the dataset and serves as a natural baseline for comparison.

#### 2. `region` (4 categories)
| Category | Dummy Variable | Reference? |
|---|---|---|
| East | *(omitted)* | **YES — Reference Category** |
| North | `region_North` | No |
| South | `region_South` | No |
| West | `region_West` | No |

**Note:** Region dummies were created for completeness but were not included in the final multiple regression model as store_type dummies already accounted for significant location-based variation.

**Why we exclude one category:** Including all categories would cause perfect multicollinearity (the "dummy variable trap"), making coefficients impossible to estimate. The omitted (reference) category's effect is captured in the intercept.

---

## Simple Regression Equations

### Model 1 — Marketing Spend

**Equation:**
```
Monthly Sales = 560,777.35 + 2.1296 × marketing_spend
```

| Term | Value | Meaning |
|---|---|---|
| Intercept | 560,777.35 | Baseline predicted monthly sales when marketing spend = $0 |
| Coefficient | 2.1296 | For every additional $1 spent on marketing, monthly sales increase by approximately $2.13 |
| R-Squared | 0.1672 | Marketing spend alone explains 16.7% of the variation in monthly sales |
| P-Value | < 0.001 | Statistically significant |

**Business Interpretation:** Marketing spend has a statistically significant positive relationship with monthly sales, but it is a relatively weak standalone predictor. The return on marketing is roughly $2.13 per $1 invested, suggesting marketing drives incremental sales but is not the primary lever.

---

### Model 2 — Footfall

**Equation:**
```
Monthly Sales = 446,410.58 + 35.678 × footfall
```

| Term | Value | Meaning |
|---|---|---|
| Intercept | 446,410.58 | Predicted monthly sales with zero store visitors (theoretical floor) |
| Coefficient | 35.678 | Each additional store visitor is associated with ~$35.68 in additional monthly sales |
| R-Squared | 0.7363 | Footfall alone explains 73.6% of the variation in monthly sales |
| P-Value | < 0.001 | Highly statistically significant |

**Business Interpretation:** Footfall (customer traffic) is the single strongest simple predictor of monthly sales. A store with 1,000 additional visitors per month can expect roughly $35,678 more in sales. This underscores the importance of traffic-driving strategies.

---

## Multiple Regression Equation

### Model 3 — Full Multiple Regression

**Equation:**
```
Monthly Sales =   120,337.80
               +    1.1655 × marketing_spend
               +   33.6644 × footfall
               + 3,001.20  × inventory_availability_pct
               - 58,920.81 × avg_discount_pct
               + 28,009.31 × store_Mall
               + 16,575.85 × store_HighStreet
               + 38,481.56 × store_Airport
```

**Model Performance:**
- R-Squared: **0.8214** (the model explains 82.1% of variance in monthly sales)
- Adjusted R-Squared: **0.8174**
- Sample Size: 320 observations

### Coefficient Explanations

| Variable | Coefficient | P-Value | Significant? | Business Meaning |
|---|---|---|---|---|
| Intercept | 120,337.80 | 0.006 | YES | Baseline predicted sales controlling for all other factors |
| `marketing_spend` | +1.1655 | < 0.001 | YES | Each additional $1 in marketing yields ~$1.17 in sales, net of other factors |
| `footfall` | +33.6644 | < 0.001 | YES | Each additional visitor contributes ~$33.66 in monthly sales |
| `inventory_availability_pct` | +3,001.20 | < 0.001 | YES | Each 1-percentage-point improvement in inventory availability adds ~$3,001 in monthly sales |
| `avg_discount_pct` | -58,920.81 | 0.110 | **NO** | Discounting appears negatively associated with sales in this model, but the relationship is not statistically significant — caution advised in over-interpreting |
| `store_Mall` | +28,009.31 | < 0.001 | YES | Mall stores earn ~$28,009 more per month than equivalent Residential stores |
| `store_HighStreet` | +16,575.85 | 0.007 | YES | High Street stores earn ~$16,576 more per month than Residential stores |
| `store_Airport` | +38,481.56 | < 0.001 | YES | Airport stores earn ~$38,482 more per month than Residential stores |

### Reference Categories
- **store_type:** `Residential` is the reference. All store_type dummy coefficients show the difference relative to a Residential store.
- `avg_discount_pct` is not statistically significant (p = 0.11) and should not be used as a basis for business decisions without further investigation.

---

## Final Model Selected

**Selected Model: Model 3 — Multiple Regression**

**Reason for selection:**
1. **Highest explanatory power:** R² = 0.8214, versus 0.7363 (footfall alone) and 0.1672 (marketing alone)
2. **Multiple business levers captured:** Includes operational (inventory), commercial (marketing, discount), traffic (footfall), and strategic (store type) dimensions
3. **Actionable for leadership:** Each coefficient maps directly to a business decision the retail chain can make
4. **Statistically robust:** Most predictors are highly significant (p < 0.001), supporting confidence in the model structure

The simple models are useful for illustrating individual relationships, but the multiple regression model is the primary analytical tool for business decision-making.
