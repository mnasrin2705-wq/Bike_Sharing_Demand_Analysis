# Bike Sharing Demand Analysis

## Project Overview
This project analyses hourly bike-sharing demand using Python and machine learning. The objective is to identify factors influencing bike rentals and build a predictive model to estimate hourly rental demand.

## Dataset
- **Source:** UCI Bike Sharing Dataset
- **File:** `hour.csv`
- **Records:** 17,379 hourly observations
- **Period:** 2011–2012
- **Target Variable:** `cnt` (Total Bike Rentals)

## Tools and Technologies
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. Data loading and exploration
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Demand analysis by season, hour, working day and weather
5. Correlation analysis
6. Train-test splitting
7. Random Forest Regression
8. Model evaluation
9. Actual vs Predicted visualization

## Key Insights

- Bike rental demand varies throughout the day.
- Clear weather has the highest average hourly rental demand.
- Heavy rain has the lowest average hourly rental demand.
- Registered users contribute a larger share of rentals than casual users.
- Temperature shows a positive relationship with bike rental demand.
- Humidity shows a negative relationship with bike rental demand.

## Machine Learning Model

**Algorithm:** Random Forest Regressor

The dataset was divided chronologically into:
- 80% training data
- 20% testing data

The model was trained using 100 decision trees.

## Model Performance

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 45.26 |
| Root Mean Squared Error (RMSE) | 69.73 |
| R² Score | 0.90 |

The model explains approximately 90% of the variation in hourly bike rental demand on the test dataset.

## Conclusion

This project demonstrates how data analysis and machine learning can be used to understand and predict bike-sharing demand. The analysis highlights the influence of time, weather and customer type on rental patterns. The Random Forest Regressor achieved promising predictive performance, making it a useful baseline model for hourly bike rental demand forecasting.

## Author
Nasrin

**Project:** Bike Sharing Demand Analysisz
