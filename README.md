# walmart-capstone-project

Walmart Weekly Sales Time Series Analysis & Forecasting

A time series analysis and forecasting project built in Python using historical Walmart sales data. This notebook explores weekly revenue trends across multiple stores, decomposes seasonal patterns, and implements a SARIMAX model to predict future sales performance.

Project Overview

• Data Preprocessing & Aggregation: Loaded raw Walmart retail data, filtered by individual Store IDs (e.g., Store 4 and Store 5), converted string dates to datetime indices, and aggregated weekly sales.
• Exploratory Data Analysis (EDA): Visualized multi-year weekly sales trajectories and conducted comparative analysis between different store locations for 2012.
• Seasonal Decomposition: Applied seasonal_decompose to separate the time series into underlying Trend, Seasonal, and Residual components.
• Predictive Modeling (SARIMAX): Configured a Seasonal AutoRegressive Integrated Moving Average with eXogenous factors (SARIMAX(1, 1, 1)x(1, 1, 0, 52)) model on a weekly Friday (W-FRI) frequency.
• Model Evaluation & Forecasting: Validated the model using one-step-ahead and dynamic forecasting from July 2012 onward—achieving an RMSE of ~$78,408—and projected future weekly sales 12 weeks ahead with confidence intervals.

Tech Stack

• Language: Python 3
• Data Manipulation: Pandas, NumPy
• Visualization: Matplotlib
• Statistical Modeling: Statsmodels (SARIMAX, seasonal_decompose)

How to Run

1. Clone this repository.
2. Ensure Walmart Dataset.csv is placed in the root directory.
3. Install dependencies:bash
pip install pandas numpy matplotlib statsmodels
Use code with caution.
4. Open and run walmart_capstone_project.ipynb in Jupyter Notebook or Google Colab.
