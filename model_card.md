# Model Card: Churn Prediction Model

## Model Details
- Model type: Random Forest Classifier
- Version: 1.0
- Trained: June 2026
- Threshold: 0.4

## Intended Use
Predict which customers are likely to churn in the next 60 days so the retention team can intervene early.

## Data Used
- Source: rfm_modeling_snapshot.csv
- Training samples: 1728 customers
- Test samples: 336 customers
- Features: 37 (recency, frequency, monetary, web activity, support tickets, demographics)
- Target: churn_next_60d (1 = churned, 0 = stayed)
- Snapshot date: 2025-09-30
- No future data was used as input features

## Performance
| Metric | Value |
|--------|-------|
| Accuracy | 80% |
| Precision (churn) | 76% |
| Recall (churn) | 88% |
| F1 Score (churn) | 82% |
| ROC-AUC | 0.878 |
| False Negatives | 20 |
| False Positives | 47 |

## Top Predictive Features
1. recency_days - most important
2. last_visit_days_ago
3. monetary_180d
4. days_since_signup
5. avg_discount_pct_180d

## Limitations
- Model cannot detect silent churners who are recently active
- Performance may degrade if customer behaviour shifts
- loyalty_tier had 58% missing values - imputed with median
- Only trained on customers up to snapshot date 2025-09-30

## Ethical Risks
- Do not use churn score alone to deny service or benefits
- High-risk customers should receive help, not punishment
- Avoid targeting specific demographic groups differently based on model output

## When NOT to Use
- Do not use for customers with less than 30 days of history
- Do not use if data is more than 30 days old without retraining
- Do not use churn score as the only factor in retention decisions

## Monitoring Needs
- Retrain every 90 days
- Monitor prediction distribution monthly
- Alert if churn rate shifts by more than 10%
- Track false negative rate in production
