# Feature-Engineering-Model-Optimization-Week-6-
# Housing Price Prediction

## Project Overview

This project was completed as part of Week 6 of the AnalystLab Africa Data Science Internship Program.

The objective of the project was to:
- Creating meaningful features from raw data
- Transforming and preparing variables for modeling
- Selecting the most relevant features
- Improving model performance through hyperparameter tuning
- Evaluating and comparing model performance before and after optimization
  
## Dataset

- Housing Prices Dataset
- Target Variable: `price`

## Feature Engineering

The following features were created:

- Total Rooms (`bedrooms + bathrooms`)
- Area per Bedroom (`area / bedrooms`)
- Parking Indicator (`has_parking`)
- Luxury Home Indicator (`luxury_home`)

## Feature Transformation

- One-Hot Encoding
- Feature Scaling
- Data Preprocessing

## Feature Selection

Feature importance analysis identified the most important predictors:

1. luxury_home
2. area
3. total_rooms
4. area_per_bedroom
5. bathrooms

## Model Used

- Random Forest Regressor

## Hyperparameter Tuning

GridSearchCV with 5-Fold Cross Validation

Best Parameters:
- n_estimators = 200
- max_depth = None
- min_samples_split = 2

## Performance Results

### Before Optimization

- RMSE: 1,182,998.66
- MAE: 796,440.16
- R² Score: 0.7231

### After Optimization

- RMSE: 1,188,162.92
- MAE: 791,000.46
- R² Score: 0.7207

## Key Findings

- Feature engineering improved understanding of housing characteristics.
- luxury_home, area, and total_rooms were the most important predictors.
- The Random Forest model explained approximately 72% of the variation in house prices.
- Hyperparameter tuning produced only minor changes, showing that the baseline model was already performing well.

## Tools Used

- Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn

## Author

Dabiri, Shakirat Temitope

Data Science Intern, AnalystLab Africa
