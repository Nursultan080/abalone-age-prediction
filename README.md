# Abalone Age Prediction

A machine learning project using the UCI Abalone dataset to predict abalone age from physical measurements.

## Project Goal

The goal of this project is to predict abalone age, measured in rings, using features such as shell weight, diameter, height, and other physical measurements.

## Dataset Source

This project uses the UCI Abalone dataset. The dataset files are included in the repository:

- `abalone.data`
- `abalone.names`

## Models Used

- Exploratory data analysis and preprocessing
- Baseline regression modeling
- Random Forest regression
- Hyperparameter tuning
- Evaluation with MAE, RMSE, and R-squared

## Final Results

The best model was a tuned Random Forest regressor:

- MAE: approximately `1.47` rings
- RMSE: approximately `2.05`
- R-squared: approximately `0.57`

## What I Learned

- How to work with a real tabular dataset from UCI
- How to compare regression models using multiple metrics
- How Random Forest models can capture non-linear patterns
- How to explain model performance in practical terms

## Tech Stack

- Python
- Jupyter Notebook
- pandas, NumPy
- scikit-learn
- matplotlib/seaborn

## Files

- `ML_PROJECT_13.ipynb` - main notebook
- `abalone.data` - dataset
- `abalone.names` - dataset documentation
