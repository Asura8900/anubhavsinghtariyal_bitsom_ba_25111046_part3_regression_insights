# Final Recommendation — Retail Chain Sales Analysis

**Prepared by:** Business Analysis Team  
**Date:** June 2026  
**Dataset:** 320 store-month observations across 4 regions and 4 store types

---

## Executive Summary

Regression analysis of 320 store-month observations identifies **footfall (customer traffic), marketing spend, and inventory availability** as the factors most strongly associated with monthly sales performance. The final multiple regression model explains **82.1% of monthly sales variance** — providing a strong evidential basis for strategic recommendations.

---

## 1. Which Factors Are Most Strongly Associated with Monthly Sales?

In order of statistical strength and practical importance:

### 🥇 Footfall (Customer Traffic) — Strongest Driver
- **Coefficient:** +$33.66 per additional visitor per month
- **Simple R²:** 0.736 — footfall alone explains 74% of sales variation
- **P-value:** < 0.001 (extremely significant)
- **Interpretation:** Monthly sales are overwhelmingly driven by how many people walk through the door. A store receiving 1,000 more visitors per month can expect approximately $33,660 more in monthly revenue, holding all else equal.

### 🥈 Inventory Availability — Operational Lever
- **Coefficient:** +$3,001 per 1-percentage-point increase in availability
- **P-value:** < 0.001
- **Interpretation:** Stores that reliably stock their full product range sell significantly more. A store improving from 80% to 90% product availability can expect to gain approximately $30,000 in monthly sales.

### 🥉 Marketing Spend — Commercial Lever
- **Coefficient (multiple model):** +$1.17 per $1 spent on marketing
- **P-value:** < 0.001
- **Interpretation:** Marketing spend produces a measurable positive return. In the multiple regression context (controlling for footfall and store type), $1 of marketing generates approximately $1.17 in sales — a positive but modest direct return. Part of marketing's effect may operate *through* driving footfall, which is captured separately.

### Store Type — Structural Advantage
- Airport stores: +$38,482 vs. Residential (baseline) — **highest structural premium**
- Mall stores: +$28,009 vs. Residential — **strong structural premium**
- High Street stores: +$16,576 vs. Residential — **moderate structural premium**
- All statistically significant (p < 0.05)

---

## 2. Which Variables Should Leadership Focus On?

| Priority | Variable | Recommended Action |
|---|---|---|
| **1** | Footfall | Drive traffic through location selection, local events, digital campaigns, and improved visibility |
| **2** | Inventory Availability | Invest in supply chain reliability; reduce stockouts; improve replenishment speed |
| **3** | Marketing Spend | Maintain marketing investment; optimise targeting to maximise traffic impact |
| **4** | Store Type Mix | Prioritise Airport and Mall format expansion; review viability of underperforming Residential stores |

---

## 3. Which Variables Should NOT Be Over-Interpreted?

### Average Discount Percentage
- **P-value:** 0.110 (not statistically significant at the 95% confidence level)
- **Coefficient:** −$58,921 per 1-unit increase in discount rate
- **Warning:** This suggests discounting may *not* reliably drive higher sales volumes in this dataset, and may even be associated with lower sales — possibly because discounting correlates with stores already struggling. **Do not expand discounting strategies based on this model alone.** A dedicated pricing experiment would be needed to isolate the true causal effect.

### Customer Rating (not included in final model)
- Customer ratings showed limited linear correlation with sales in preliminary analysis and were excluded from the final model. While customer satisfaction matters, the relationship with monthly sales appears more complex and non-linear.

---

## 4. Business Recommendations

### Recommendation 1: Prioritise Traffic-Driving Investments
Footfall is the single most powerful predictor of monthly sales. Leadership should treat store visitor numbers as a primary KPI. This means:
- Investing in catchment area marketing (local SEO, outdoor advertising, events)
- Evaluating underperforming stores for accessibility and visibility improvements
- Using footfall data as the primary input for revenue forecasting

### Recommendation 2: Reduce Inventory Stockouts
The $3,001 per percentage point relationship between inventory availability and sales means that operational improvements have a direct, measurable revenue impact. A programme to improve inventory fill rate from 85% to 95% could be worth approximately $30,000 per store per month.

### Recommendation 3: Review Store Format Strategy
Airport stores outperform Residential stores by ~$38,000/month on a like-for-like basis. Mall stores outperform by ~$28,000/month. Leadership should:
- Assess the feasibility of expanding Airport and Mall format presence
- Evaluate whether Residential stores with persistently poor performance should be converted, relocated, or closed
- Investigate what drives High Street variability (the widest residual spread)

### Recommendation 4: Conduct a West Region Diagnostic
Three of the five stores with the largest negative residuals (model over-prediction) are in the West region. This pattern suggests a regional factor — competition density, economic conditions, or demographic mismatch — that warrants targeted investigation.

### Recommendation 5: Do Not Cut Marketing Spend
While the direct marketing ROI appears modest (~$1.17 per $1 spent in a controlled model), marketing likely has an indirect impact through driving footfall. Cutting marketing spend risks a compounding negative effect on traffic and sales that the simple coefficient understates.

---

## 5. Risks and Limitations Leadership Should Keep in Mind

| Risk | Detail |
|---|---|
| **Omitted variables** | The model explains 82% of variance. The remaining 18% includes factors such as local competition quality, economic conditions, weather, and consumer sentiment — none of which are in the dataset |
| **Linearity assumption** | The model assumes linear relationships. Some predictors (e.g. discounting) may have non-linear or threshold effects |
| **Time period** | The dataset covers only 4 months (Jan–Apr 2025). Seasonal patterns, year-on-year trends, and cyclical effects are not captured |
| **No causal proof** | See section below |
| **Residual heterogeneity** | Prediction errors are not uniformly distributed — the West region and certain store types have systematically larger errors, suggesting a pooled model may not equally serve all business units |

---

## 6. Why Regression Shows Association, Not Causation

Regression analysis identifies **statistical associations** between variables, not causal mechanisms. For example:

- The positive association between marketing spend and sales could be partly because **better-performing stores are allocated higher marketing budgets** — meaning the relationship is partially reversed causation.
- Footfall could be driven by factors entirely outside the business's control (e.g., a new transport link, seasonal patterns, competitor closure), meaning increasing footfall may not be as simple as a single lever.
- Inventory availability may correlate with sales because **high-demand products are more likely to stock out** — meaning stores with higher natural demand show both higher sales and lower availability at times, creating a complex dynamic.

**To establish causation, the business would need controlled experiments** (A/B tests on marketing budgets, inventory restocking protocols, or store format changes) rather than observational regression alone.

---

## Conclusion

The regression evidence is clear: **footfall, inventory availability, marketing spend, and store format** are the primary levers of monthly sales performance. The multiple regression model provides a statistically robust, business-relevant framework for decision-making. Leadership should focus most urgently on traffic generation and inventory reliability — the two variables with the strongest, most actionable coefficients — while treating discounting strategy with caution pending further investigation.
