# ML-Diabetes-Prediction
# Diabetes Prediction

Predicts the probability that a patient has diabetes from eight clinical measurements.

## Files
- diabetes.ipynb: full analysis and model
- diabetes.csv: dataset
- Diabetes Prediction Report.pdf: written report

## Dataset
Pima Indians Diabetes Database (diabetes.csv), from Kaggle: Diabetes Database

It has 768 rows, 9 columns and no blank cells. Zeros in Glucose, BloodPressure, SkinThickness, Insulin and BMI are impossible values, so they were treated as missing and replaced by the training-set median.

## Requirements
- Python 3.14.0
- pandas 3.0.6
- scikit-learn 1.9.1
- numpy 2.5.3
- matplotlib 3.11.2
- ipykernel

## How to run
1. pip install pandas scikit-learn numpy matplotlib ipykernel
2. Keep diabetes.ipynb and diabetes.csv in the same folder.
3. Open diabetes.ipynb and click Run All.

## Random seed
42

## Results (test set, 154 patients, threshold 0.19)
- Model: logistic regression
- Recall: 0.981
- Precision: 0.500
- F1: 0.662
- ROC-AUC: 0.813
- PR-AUC: 0.673 (baseline 0.351)

## Acknowledgements
- Libraries: pandas, NumPy, matplotlib, scikit-learn.
- AI assistance: Claude helped codes
