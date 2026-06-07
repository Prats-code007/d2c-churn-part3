# Part 3: Churn Prediction Model & Model Card

## Project Overview
Churn prediction model for a D2C personal care brand to identify customers likely to churn in the next 60 days.

## Files
- churn_model.ipynb - Full model training notebook
- model.pkl - Saved Random Forest model
- metrics.json - Model performance metrics
- error_analysis.md - False positive/negative analysis
- model_card.md - Full model card
- requirements.txt - Python dependencies

## How to Run
1. pip install -r requirements.txt
2. Place CSV files in /Users/pratikshaupadhyay/Desktop/capstone/
3. Open churn_model.ipynb in Jupyter
4. Run all cells in order

## Model Performance
- ROC-AUC: 0.878
- Accuracy: 80%
- Recall (churn): 88%
- Threshold: 0.4

## Load the Model
import joblib
model = joblib.load('model.pkl')
predictions = model.predict(X_test)

## Key Findings
- recency_days is the most important feature
- Random Forest outperforms Logistic Regression
- 20 false negatives out of 168 actual churners
- Threshold 0.4 chosen to maximise recall
