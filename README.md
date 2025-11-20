# README

Kalman Filter–based State Space Model Forecasting with SARIMA and Holt-Winters Comparison

## Overview

This project implements a complete forecasting workflow using a custom State Space Model with a Kalman Filter. It evaluates performance against two traditional forecasting methods: SARIMA and Holt-Winters. The approach is designed for daily time series with at least three years of data and includes modeling of level, trend, and weekly seasonality.

The system estimates model variances using Maximum Likelihood, performs filtering, generates multi-step forecasts, and evaluates accuracy over different forecast horizons.



## Dataset Requirements

Your dataset must be placed at the following path:


/content/kalman_filter_ssm_dataset.csv

The dataset must include two columns:

* date
* value

The date field must be in a valid date format. The dataset must contain at least three years of daily observations to ensure proper model performance.



## What the Program Does

### 1. Data Loading

The program loads the dataset, validates column names, sorts by date, and splits the data into training and testing segments. The last ninety days are held out for forecast evaluation.

### 2. State Space Model Design

The model uses the following state components:

* Level
* Trend
* Weekly seasonal effects represented as a seven-element seasonal vector

The model matrices include:

* Observation matrix
* Transition matrix
* Process noise covariance
* Observation noise variance

Seven seasonal states rotate cyclically to capture weekly periodicity.

### 3. Kalman Filter Implementation

A custom implementation of the Kalman Filter is used. For each observation, the filter performs:

* State prediction
* Observation prediction
* Residual computation
* Kalman gain calculation
* State and covariance updates

The filter also produces one-step-ahead predictions for training data.

### 4. Variance Parameter Estimation

Process and observation noise variances are estimated using Maximum Likelihood. The likelihood is computed using the Kalman Filter, and optimization is performed using the L-BFGS-B method.

The parameters estimated are:

* Level variance
* Trend variance
* Seasonal variance
* Observation variance

### 5. Forecast Generation

After fitting, the model performs multi-step forecasting for ninety days by recursively propagating the last filtered state through the transition matrix.

The forecast is saved as a CSV file.

### 6. Baseline Models

Two classical benchmark models are fitted on the same training data:

1. SARIMA
2. Holt-Winters (Exponential Smoothing)

Both models generate ninety-day forecasts for comparison. These forecasts are also saved as CSV files.

### 7. Evaluation Metrics

Forecast accuracy is evaluated for three horizons:

* Seven days
* Thirty days
* Ninety days

Metrics include:

* Root Mean Squared Error
* Mean Absolute Error
* Mean Absolute Percentage Error

The results are saved as a CSV file.

### 8. Forecast Visualization

A comparison plot showing actual values versus forecasts is generated and saved as an image file.

### 9. Summary Output

The script prints details such as:

* Training window size
* Forecast horizon
* Fitted variance parameters
* Locations of saved output files


## Output Files Produced

The following files are saved to the output directory:

* kalman_ssm_forecast.csv
* sarima_forecast.csv
* holt_winters_forecast.csv
* forecast_metrics_by_horizon.csv
* forecast_comparison.png



## How to Run

1. Place your dataset at the required path.
2. Run the script in a Python environment with all dependencies installed.
3. Review printed results and generated CSVs to interpret forecasting performance.


## Key Dependencies

* numpy
* pandas
* scipy
* statsmodels
* scikit-learn
* matplotlib



## Purpose

This project demonstrates:

* Construction of a custom State Space Model
* Use of the Kalman Filter for forecasting
* Parameter estimation using likelihood optimization
* Practical comparison with standard statistical forecasting models

This makes it suitable for academic submissions, forecasting research, and practical time series analysis.

