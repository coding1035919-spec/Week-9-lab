# Week 9 Lab - Optimising AI Models

## Overview
This project focuses on improving machine learning model performance through hyperparameter tuning using the Random Forest Regressor algorithm.

The California Housing dataset was used to build a baseline model, perform manual hyperparameter tuning, and apply automated hyperparameter optimization using Hyperopt.

---

## Dataset

The California Housing dataset contains information about housing districts in California.

Features include:

- Median Income
- House Age
- Average Rooms
- Average Bedrooms
- Population
- Average Occupancy
- Latitude
- Longitude

Target:

- Median House Value

---

## Data Preparation

The following preprocessing steps were applied:

1. Load California Housing dataset
2. Split data into training and testing sets
3. Use an 80/20 train-test split
4. Set random state to 42 for reproducibility

---

## Baseline Model

The baseline model used:

1. RandomForestRegressor
   - Default parameters
   - random_state = 42

Performance Metric:

- Mean Squared Error (MSE)

Baseline Result:

- MSE = 0.2554

---

## Manual Hyperparameter Tuning

The following hyperparameters were explored:

- n_estimators
- max_depth
- min_samples_split
- min_samples_leaf
- min_weight_fraction_leaf
- max_features
- max_leaf_nodes
- min_impurity_decrease
- max_samples

Multiple parameter combinations were evaluated to identify the best-performing model.

Manual Tuning Result:

- MSE = 0.2554

---

## Automated Hyperparameter Tuning

Hyperopt was used to automatically search for optimal hyperparameter values.

Optimization Method:

- Bayesian Optimization
- Tree of Parzen Estimators (TPE)

Hyperopt Search Parameters:

- n_estimators
- max_depth
- min_samples_leaf
- min_weight_fraction_leaf
- max_features
- max_leaf_nodes
- min_impurity_decrease
- max_samples

Automated Tuning Result:

- MSE = 0.5888

---

## Model Evaluation

Performance was measured using:

- Mean Squared Error (MSE)

Comparison:

| Model | MSE |
|---------|---------|
| Baseline Random Forest | 0.2554 |
| Manual Tuning | 0.2554 |
| Hyperopt Tuning | 0.5888 |

Lower MSE indicates better model performance.

---

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-Learn
- Hyperopt
- Matplotlib

---

## Learning Outcomes

By completing this project, I learned how to:

- Build a Random Forest Regression model
- Evaluate regression performance using Mean Squared Error
- Implement manual hyperparameter tuning
- Apply automated hyperparameter optimization using Hyperopt
- Compare different model configurations
- Analyze the impact of hyperparameters on model performance

---

## Conclusion

The baseline Random Forest model achieved the best performance in this experiment with an MSE of 0.2554.

Manual tuning achieved the same result, while the Hyperopt configuration tested in this lab produced a higher error value.
