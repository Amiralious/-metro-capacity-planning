# Ridership Analysis and Metro Capacity Planning

## Project Overview
This project focuses on analyzing and predicting metro ridership patterns to support efficient metro capacity planning. The study is based on real-world public transportation data from Toronto and investigates changes in travel behavior during the COVID-19 period.

Each metro train has an estimated capacity of approximately 600 passengers. By predicting ridership, the project aims to estimate the number of metro trains required for different stations, corridors, and time periods.

---

## Problem Statement
Public transportation systems experienced significant uncertainty during the COVID-19 pandemic. Metro ridership patterns changed due to lockdowns, remote work, and public health restrictions.

The goal of this project is to build predictive models that:
- Forecast metro passenger ridership under different conditions
- Translate ridership predictions into required metro capacity
- Support data-driven operational planning decisions

---

## Dataset Description
The dataset contains historical metro ridership records with the following key features:

- Year
- Month
- Day
- Week Number
- Corridor
- Station
- Period (AM Peak, Midday, PM Peak, Evening, Weekend/Holiday)
- Workday (working day indicator)
- COVID-19 indicator
- Ridership (number of passengers)
- Number of Metro Trains (historical value, not necessarily optimal)

Important notes:
- `Ridership` is the target variable.
- `Year` and `Number of Metro Trains` are NOT used as input features for model training.

---

## Prediction Tasks
This project addresses three prediction scenarios:

### Task 1: No Historical Information
Predict ridership using only information from the same time window.
- No access to previous ridership values
- `Year` and number of metro trains are excluded

### Task 2: One-Week-Ahead Prediction
Predict ridership one week in advance.
- Previous time windows are allowed
- `Year` and number of metro trains are excluded

### Task 3: Next-Day Prediction
Predict ridership for the next day for more accurate metro capacity allocation.
- Uses recent historical data
- `Year` and number of metro trains are excluded

---

## Methodology
The project workflow includes:
- Exploratory Data Analysis (EDA)
- Data preprocessing and cleaning
- Feature engineering
- Feature importance analysis
- Time-aware train-test splitting
- Machine learning model development

Baseline and advanced models include:
- Linear Regression
- Random Forest Regressor
- Gradient Boosting-based models

---

## Evaluation Metrics
Models are evaluated using:
- R² Score
- RMSE (Root Mean Squared Error)
- RMAE (Relative Mean Absolute Error)
- MAPE (Mean Absolute Percentage Error)

---

## How to Run
```text
1. Clone the repository from GitHub to your local machine:
   git clone https://github.com/Amiralious/metro-capacity-planning.git

2. Move into the project directory:
   cd metro-capacity-planning

3. Install the required dependencies:
   pip install -r requirements.txt

4. Run the preprocessing and analysis notebook:
   jupyter notebook notebooks/Preprocessing.ipynb
