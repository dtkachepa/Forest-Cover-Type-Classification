# Task 3 – Forest Cover Type Classification

## Objective
Build a multi-class classification model to predict forest cover type using cartographic variables from the UCI Covertype dataset.

## Preprocessing
- Verified no missing values
- Confirmed dataset integrity
- Used stratified 80/20 train-test split
- Adjusted class labels (1–7 → 0–6) for XGBoost compatibility

Note: Categorical variables (Wilderness_Area and Soil_Type) were already one-hot encoded in the dataset.

## Models Implemented
1. Logistic Regression (baseline)
2. Random Forest
3. XGBoost

## Evaluation Metrics
- Accuracy
- Macro F1 Score
- Confusion Matrix
- Feature Importance

Macro F1 was prioritized due to class imbalance.

## Final Model Selected
Tuned Random Forest

Test Accuracy: 0.9650  
Macro F1 Score: 0.9391  

The tuned Random Forest achieved the best balanced performance across all classes and was selected as the final model.