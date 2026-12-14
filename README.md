# Bicycle Traffic Analysis and Forecasting

## Project Overview

This project focuses on analyzing and forecasting bicycle traffic using historical bicycle crossing data from the Fremont Bridge bicycle counter in Seattle.

The project includes Exploratory Data Analysis (EDA), daily bicycle traffic forecasting, and an optional hourly forecasting extension using Machine Learning techniques.

The main objective is to identify traffic patterns and predict future bicycle crossings using historical data.

## Dataset

- **Dataset:** Fremont Bridge Bicycle Counter
- **Source:** [Seattle Open Data Portal](https://cos-data.seattle.gov/api/views/65db-xm6k/rows.csv?accessType=DOWNLOAD)
- **Analysis Period:** January 1, 2023 – November 30, 2026
- **Target Variable:** Total bicycle crossings

The dataset contains hourly bicycle crossing records, including total crossings and separate west-sidewalk and east-sidewalk counts.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project Tasks

### Task 1: Exploratory Data Analysis (EDA)

Performed exploratory data analysis to understand historical bicycle traffic patterns.

Activities included:

- Data loading and inspection
- Missing-value and duplicate checking
- Date and time filtering
- Hourly-to-daily aggregation
- Weekday traffic analysis
- Monthly and yearly traffic analysis
- 30-day rolling average analysis
- Data visualization

**Key observations:**

- Tuesday recorded the highest average weekday traffic.
- Sunday recorded the lowest average weekday traffic.
- July recorded the highest average monthly traffic.
- December recorded the lowest average monthly traffic.

### Task 2: Daily Bicycle Traffic Forecasting

Developed a Random Forest Regressor to forecast daily bicycle crossings for December 1–7, 2026.

**Feature Engineering:**

- `lag_1`: Previous day's traffic
- `lag_7`: Same day in the previous week
- `lag_14`: Same day two weeks earlier
- `rolling_mean_7`: Previous seven-day average

**Model:** Random Forest Regressor

**Model Parameters:**

- Number of estimators: 300
- Minimum samples per leaf: 3
- Random state: 42

**Model Evaluation:**

| Metric | Random Forest | Seasonal Naive |
|---|---:|---:|
| MAE | 871.05 | 1206.50 |
| RMSE | 1208.09 | 1585.02 |

The Random Forest model achieved lower prediction errors than the seasonal naive baseline on the test dataset.

### Optional Task: Hourly Bicycle Traffic Forecasting

Extended the forecasting approach to predict bicycle crossings for every hour over seven days, from December 1–7, 2026.

**Feature Engineering:**

- `lag_1`: Previous hour's traffic
- `lag_24`: Same hour on the previous day
- `lag_168`: Same hour in the previous week
- `rolling_mean_24`: Previous 24-hour average

**Model:** Random Forest Regressor

**Model Evaluation:**

| Metric | Random Forest | Seasonal Naive |
|---|---:|---:|
| MAE | 19.21 | 63.24 |
| RMSE | 27.60 | 101.04 |

The Random Forest model performed better than the seasonal naive baseline on the hourly test period.

A total of 168 hourly predictions were generated using recursive forecasting.

## Conclusion

This project demonstrates the application of Python-based data analysis and machine learning techniques to a real-world bicycle traffic forecasting problem.

It covers data preprocessing, exploratory data analysis, time-series feature engineering, Random Forest regression, baseline comparison, model evaluation, and recursive forecasting.

The optional hourly forecasting extension provides a more detailed view of expected bicycle traffic patterns.

## Author

**Kuralnithi K.**

B.Tech – Information Technology

Kumaraguru College of Technology