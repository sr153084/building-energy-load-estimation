# Building Energy Load Estimation

## Project Overview
This project aims to estimate the heating and cooling loads of buildings based on their architectural and design features using Machine Learning regression models.

The project uses the UCI Energy Efficiency dataset and explores different regression approaches to evaluate their predictive performance.

## Dataset
- **Source:** [UCI Energy Efficiency Dataset](https://archive.ics.uci.edu/dataset/242/energy+efficiency)
- **Samples:** 768 building designs
- **Input Features:** 8 building design features
- **Target Variables:**
  - Heating Load
  - Cooling Load

## Project Workflow
1. Data Loading and Exploration
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature Correlation Analysis
5. Train, Validation, and Test Split
6. Linear Regression Baseline
7. Random Forest Regression
8. Model Comparison and Evaluation
9. Feature Importance Analysis
10. Residual Analysis

## Models
- Linear Regression
- Multi-output Random Forest Regressor
- Separate Random Forest Regressors for Heating and Cooling Load

## Evaluation Metrics
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

## Final Test Results

| Target | MAE | RMSE |
|---|---:|---:|
| Heating Load | 0.3383 | 0.4700 |
| Cooling Load | 1.0998 | 1.7011 |

The separate Random Forest models achieved the best validation performance among the evaluated approaches.

## Key Findings
- Random Forest outperformed the Linear Regression baseline.
- Separate Random Forest models performed better than the multi-output model on the validation set.
- Heating Load predictions were more accurate than Cooling Load predictions.
- Relative Compactness was the most important feature for Heating Load.
- Overall Height was the most important feature for Cooling Load.

## Limitations
- The dataset contains simulated building designs rather than real-world measured energy consumption.
- The dataset includes only 768 samples and eight input features.
- Real-world factors such as weather conditions, occupancy, and building materials are not included.
- Feature importance does not establish causal relationships.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Sklearn
- seaborn
- Seaborn
- Scikit-learn
- Jupyter Notebook
