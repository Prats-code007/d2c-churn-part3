# Error Analysis

## Model: Random Forest | Threshold: 0.4

## False Positives (Predicted churn, actually stayed)
These customers were flagged as churners but stayed. Business risk: wasted retention budget.

| Customer | Recency | Frequency | Monetary | Predicted Prob |
|----------|---------|-----------|----------|----------------|
| CUST00044 | 72 days | 1 order | Rs 899 | 0.58 |
| CUST00109 | 92 days | 2 orders | Rs 1622 | 0.62 |
| CUST00192 | 55 days | 3 orders | Rs 2263 | 0.44 |
| CUST00335 | 148 days | 2 orders | Rs 1328 | 0.68 |
| CUST00437 | 151 days | 1 order | Rs 729 | 0.93 |

Analysis: These customers have high recency (inactive for long) which triggered the model, but they ended up staying. They may have been occasional buyers with long natural gaps between purchases.

## False Negatives (Predicted stay, actually churned) - MORE DANGEROUS
These customers were missed by the model. Business risk: lost customers with no intervention.

| Customer | Recency | Frequency | Monetary | Predicted Prob |
|----------|---------|-----------|----------|----------------|
| CUST00184 | 14 days | 3 orders | Rs 2456 | 0.02 |
| CUST00247 | 57 days | 2 orders | Rs 937 | 0.36 |
| CUST00414 | 3 days | 1 order | Rs 311 | 0.30 |
| CUST00438 | 64 days | 3 orders | Rs 2466 | 0.33 |
| CUST00531 | 43 days | 2 orders | Rs 648 | 0.35 |

Analysis: CUST00184 and CUST00414 are dangerous misses - they were recently active but still churned. This suggests churn was driven by product dissatisfaction or price, not inactivity. The model cannot detect these silent churners well.

## Business Recommendations
- False Positives: Cost is low - sending unnecessary retention emails is acceptable
- False Negatives: More dangerous - consider lowering threshold to 0.3 to catch more churners
- Monitor CUST00184 type customers - recently active but churning silently
