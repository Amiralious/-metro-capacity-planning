# Ridership Analysis and Train Capacity Planning

## Project Overview
This project focuses on predicting train ridership patterns and estimating the required train capacity during the COVID-19 period. The study is based on real-world ridership data from Toronto and aims to support data-driven capacity planning under changing travel behaviors.

Each train has an approximate capacity of 600 passengers, and the ultimate goal is to estimate how many trains are required for different stations, time periods, and conditions.

---

## Problem Statement
The COVID-19 pandemic significantly altered public transportation usage patterns. Accurate demand forecasting became critical to avoid both under-capacity (overcrowding) and over-capacity (resource waste).

This project develops machine learning models to:
- Predict passenger ridership
- Translate predicted ridership into required train capacity
- Analyze how temporal, spatial, and contextual factors affect demand

---

## Dataset Description
The dataset contains historical ridership records with the following key features:

- Year
- Month
- Day
- Week Number
- Corridor
- Station
- Period (AM Peak, Midday, PM Peak, Evening, Weekend/Holiday)
- Workday (Working day or not)
- COVID-19 indicator
- Number of Trains (historical, not necessarily optimal)
- Ridership (target variable)

Note: The `Number of Trains` feature is **not used** as an input feature for prediction.

---

## Prediction Tasks
The project is structured around three prediction scenarios:

### Task 1: No Historical Information
Predict ridership using only features of the same time window.
- No access to previous ridership values
- Year and number of trains are excluded

### Task 2: One-Week-Ahead Prediction
Predict ridership one week in advance.
- Allowed to use previous time windows
- Year and number of trains are excluded

### Task 3: Next-Day Prediction
Predict ridership for the next day for more precise capacity allocation.
- Uses recent historical patterns
- Year and number of trains are excluded

---

## Methodology
The workflow of the project includes:

- Exploratory Data Analysis (EDA)
- Feature engineering
  - Cyclical encoding for days and weeks
  - Categorical encoding using One-Hot Encoding
- Feature importance analysis
  - Correlation analysis
  - Mutual Information
  - Random Forest feature importance
- Time-series aware train-test splitting
- Model training and evaluation

Baseline and advanced models may include:
- Linear Regression
- Random Forest Regressor
- Gradient Boosting methods

---

## Evaluation Metrics
All models are evaluated using the following metrics:

- R² Score
- RMSE (Root Mean Squared Error)
- RMAE (Relative Mean Absolute Error)
- MAPE (Mean Absolute Percentage Error)

---

## Repository Structure
```text
ridership/
│
├── data/
│   └── Ridership.csv
│
├── notebooks/
│   └── Preprocessing.ipynb
│
├── README.md
└── requirements.txt
