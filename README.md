# Sparkify Churn Prediction (Kaggle X-HEC)

Python for Data Science project — MSc Data Science & AI for Business (X-HEC)  
Authors: Victor Piana and Hugo Vandenbussche

Full report: [Churn_Prediction_Report_Victor_Hugo.pdf](Churn_Prediction_Report_Victor_Hugo.pdf)

## Results Summary

- Metric: Balanced Accuracy (course benchmark: 0.52547)
- Final pipeline: 4 temporal snapshots, active-user filtering, 41 selected features, blend of tuned HistGradientBoosting + Random Forest + Logistic Regression (0.4 / 0.2 / 0.4), decision threshold = 0.53 (user `1261737` set to 0)
- 5-fold temporal CV: 0.7294 ROC-AUC / 0.6800 Balanced Accuracy
- Kaggle Public Leaderboard: 0.68721
- Kaggle Private Leaderboard: 0.66241 (9th place, +19 positions)
