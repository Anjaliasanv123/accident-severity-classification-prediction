# accident-severity-classification-prediction
# Accident Severity Classification and Prediction

Goal: Predict accident severity (Slight, Serious, Fatal).

Dataset: https://data.mendeley.com/datasets/xytv86278f
(Tarikwa Tesfa Bedane), 12316 rows, 32 columns.

Steps: removed duplicates, filled missing values,
extracted hour from time, charts, model training.

Observations: most accidents are slight. Peaks at
5 PM and 8 AM. Friday is highest, Sunday lowest.

| Model | Accuracy | Serious recall | Fatal recall |
|---|---|---|---|
| Decision Tree | 0.64 | 0.36 | 0.52 |
| Random Forest (default) | 0.85 | 0.00 | 0.00 |
| Random Forest (tuned) | 0.80 | 0.24 | 0.03 |

Limitation: data is imbalanced and predictions for
serious and fatal cases are weak.

Future work: SMOTE, feature selection, cross-validation.
