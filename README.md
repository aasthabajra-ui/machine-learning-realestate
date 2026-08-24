# machine-learning-realestate
## Overview

This was a group machine learning project completed as part of my Master's in Business Analytics.

The objective was to develop machine learning models to predict residential house prices using the Ames Housing Dataset.

## Objective

The main objective was to predict `SalePrice` based on a wide range of property characteristics.

These included information related to:

- Property size
- Location
- Overall quality
- Year built
- Basement characteristics
- Garage characteristics
- Rooms and bathrooms
- Exterior and interior features
- Sale information

## Approach

The project followed a complete machine learning workflow:

- Data loading
- Data exploration
- Data preprocessing
- Handling missing values
- Feature preparation
- Exploratory data analysis
- Model development
- Model comparison
- Hyperparameter tuning
- Model evaluation

## Models and Techniques

The project explored several regression approaches, including:

- Elastic Net
- Decision Tree Regressor
- Bagging Regressor
- Extra Trees Regressor
- LightGBM
- CatBoost

Hyperparameter optimisation was also explored using Bayesian optimisation with Optuna.

## Model Evaluation

The models were evaluated using:

- R²
- Adjusted R²
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)

Bayesian optimisation improved the selected model's R² from approximately 0.90 to 0.95 and adjusted R² from approximately 0.89 to 0.95.

## Key Learning

One of the main takeaways from this project was the importance of model comparison and tuning.

A model can perform reasonably well initially, but tuning the parameters and evaluating the model carefully can improve its ability to generalise to unseen data.

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- LightGBM
- CatBoost
- Optuna

## Team Project

This was a collaborative project.

The project involved dividing analytical and modelling tasks across team members and combining the work into one machine learning workflow.

## Files

- `Machine_Learning_Group_Assignment.ipynb` — Main notebook
- `README.md` — Project documentation
