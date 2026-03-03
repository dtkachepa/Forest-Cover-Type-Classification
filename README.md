# Forest Cover Type Classification

## Objective
Build a multi-class classification model to predict forest cover type using cartographic variables from the UCI Covertype dataset.

## Dataset

UCI Forest Cover Type Dataset  
Source: https://archive.ics.uci.edu/dataset/31/covertype

Download the dataset and place the file in the project root directory (same folder as the notebook).

Expected file:
covtype.data

## Preprocessing
- Verified no missing values
- Confirmed dataset integrity
- Used stratified 80/20 train-test split
- Adjusted class labels (1–7 → 0–6) for XGBoost compatibility

Note: Categorical variables (Wilderness_Area and Soil_Type) were already one-hot encoded in the dataset. Refer to covtype.info for more insights about the data.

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

## Best Model
Tuned Random Forest

Test Accuracy: 0.9650  
Macro F1 Score: 0.9391  

The tuned Random Forest achieved the best balanced performance across all classes and was selected as the final model.
