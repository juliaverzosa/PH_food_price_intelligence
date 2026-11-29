<div align="center">

# Philippine Food Price Intelligence

### Forecasting Food Prices in the Philippines Using XGBoost and Recursive Machine Learning Forecasting

An end-to-end machine learning project that predicts future food prices across the Philippines and transforms forecasts into regional analytical reports for trend monitoring and market analysis.

<br>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-Regression-0066CC?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

<br>

*Machine Learning • Time Series Forecasting • Predictive Analytics • Data Science*

</div>

---

## Overview

This project develops an end-to-end machine learning pipeline for forecasting food prices across the Philippines using **XGBoost Regression**. Historical food price records are transformed into predictive models through data preprocessing, feature engineering, and recursive forecasting techniques, enabling multi-month price projections at the commodity, region, and area levels.

Beyond forecasting, the project generates regional analytical outputs that summarize projected price trends, identify areas contributing to higher regional prices, and quantify expected price changes across Philippine regions. These outputs provide a structured foundation for monitoring food price dynamics and supporting further analytical or visualization applications.

---

## Project Highlights

| | |
|:---|:---|
| **Machine Learning Model** | XGBoost Regressor |
| **Forecast Horizon** | 12 Months |
| **Prediction Granularity** | Commodity × Region × Area |
| **Regional Coverage** | 18 Philippine Regions |
| **Forecast Groups** | 4,313 Commodity–Region–Area Combinations |
| **Programming Language** | Python |
| **Primary Libraries** | Pandas, NumPy, Scikit-learn, XGBoost |
| **Project Outputs** | Forecast Summaries, Regional Intelligence Reports, Price Change Analysis |

---

## Key Features

- End-to-end machine learning workflow for food price forecasting
- Time-series feature engineering using temporal and lag-based variables
- XGBoost regression model for predictive price estimation
- Recursive multi-step forecasting over a 12-month horizon
- Regional aggregation of forecast results
- Area-level intelligence for regional price analysis
- Regional price change analysis and reporting

---

> **Project Status**  
> Interactive dashboard development is planned as the next phase of the project.


## Project Workflow

The project follows a structured machine learning pipeline that transforms historical food price records into regional forecasting intelligence.

```text
Historical Food Price Data
            │
            ▼
Data Cleaning & Preprocessing
            │
            ▼
Exploratory Data Analysis
            │
            ▼
Feature Engineering
            │
            ▼
XGBoost Model Training
            │
            ▼
Model Evaluation
            │
            ▼
Recursive 12-Month Forecasting
            │
            ▼
Regional Intelligence Generation
            │
            ▼
Analytical Reports
```

Each stage of the pipeline builds upon the previous one, allowing historical observations to be transformed into multi-month forecasts and summarized into regional analytical outputs.

---

## Dataset

The dataset integrates multiple food commodity groups that represent commonly consumed food products in the Philippines, including:

- Cereals
- Condiments
- Fish
- Fruits and Vegetables
- Livestock
- Poultry

These datasets were collected, cleaned, standardized, and integrated into a unified time-series dataset suitable for machine learning forecasting.

Each observation represents a food price record containing information about the commodity, location, observation period, and corresponding price value.

### Primary Variables

| Variable | Description |
|-----------|-------------|
| Date | Observation date |
| Commodity | Food commodity |
| Region | Administrative region |
| Area | Province or city |
| Price | Average recorded food price |

The dataset was cleaned, standardized, and transformed into a time-series format suitable for machine learning and recursive forecasting.

---

## Methodology

The project is organized into four major stages.

### 1. Data Preparation

Historical food price records were cleaned and standardized before model development.

This stage included:

- handling missing values
- standardizing categorical values
- formatting dates
- validating data consistency
- preparing time-series observations

---

### 2. Exploratory Data Analysis

Exploratory analysis was performed to understand historical food price behavior.

The analysis focused on:

- price distributions
- commodity trends
- regional variation
- seasonal patterns
- missing values
- outlier detection


#### Commodity Price Analysis

The analysis examined differences in food prices across commodity groups to understand variations in price behavior.

![Top Commodities by Predicted Average Price](reports/figures/top_commodities_by_predicted_average_price.png)

### 3. Feature Engineering

Historical food price records were transformed into predictive features to help forecasting models learn price behavior.

Engineered features include:

- **Temporal features:** Year, Month, and Quarter to capture seasonal patterns
- **Lag features:** Previous prices (1, 3, 6, and 12 months) to capture historical dependencies
- **Rolling statistics:** Moving averages and variability measures to capture trends and price volatility
- **Commodity and geographic features:** Food categories and location information to capture differences across markets

These features allow models to learn short-term movements, long-term trends, seasonal behavior, and regional price differences.

---

### 4. Forecasting Pipeline

Three forecasting approaches were developed and evaluated:

- Naive Forecasting Baseline
- Random Forest Regressor
- XGBoost Regressor

Model performance was compared using MAE, RMSE, MAPE, and R². XGBoost achieved the best overall performance and was selected as the final forecasting model.

The selected model was applied using recursive forecasting to generate 12-month predictions for each commodity-region-area combination.

Forecast results were then aggregated into regional analytical reports, providing insights into projected food price movements across the Philippines.

### 5. Model Evaluation

Three forecasting approaches were evaluated to identify the best-performing model for Philippine food price forecasting:

- Naive Forecasting Baseline
- Random Forest Regressor
- XGBoost Regressor

Models were compared using regression evaluation metrics:

| Model | MAE | RMSE | MAPE | R² |
|-------|-----|------|------|----|
| Naive Forecast | 7.68 | 14.80 | 4.74% | 0.9897 |
| Random Forest | 7.26 | 13.46 | 4.50% | 0.9915 |
| XGBoost | **1.67** | **6.84** | **0.92%** | **0.9978** |

XGBoost achieved the strongest overall performance, with the lowest prediction errors and highest explained variance. Therefore, XGBoost was selected as the final forecasting model for generating future food price predictions.

## XGBoost Performance

The selected XGBoost model was further analyzed through prediction comparisons and evaluation visualizations.

![Model Comparison - RMSE](reports/figures/model_comparison_rmse.png)

![Model Comparison - MAE](reports/figures/model_comparison_mae.png)

![Model Comparison - MAPE](reports/figures/model_comparison_mape.png)

![Model Comparison - R-squared](reports/figures/model_comparison_r_squared.png)

![Predicted Price vs Actual Price (XGBoost)](reports/figures/xgboost_vs_actual_prices.png)

The results demonstrate that XGBoost effectively captures historical food price patterns and provides accurate forecasts across different commodity and geographic combinations.

---

# Recursive Forecasting

The selected XGBoost model generates future food price predictions using a recursive forecasting approach.

The model predicts one future period at a time, using previous predictions as inputs for subsequent months.

Forecasting configuration:

| Parameter | Value |
|-----------|-------|
| Forecast Horizon | 12 Months |
| Prediction Level | Commodity × Region × Area |
| Forecast Method | Recursive Forecasting |

---

# Regional Intelligence

Forecast results are aggregated into regional analytical reports to transform individual predictions into interpretable insights.

Generated outputs include:

| Output | Description |
|--------|-------------|
| Regional Food Price Summary | Aggregated forecast values by region and forecast period |
| Regional Food Price Intelligence | Regional trends and area-level price contributions |
| Regional Price Change Analysis | Projected increases and decreases in food prices |

These outputs enable analysis of regional price trends, geographic differences, and future food price movements across the Philippines.

![Regional Food Price Trends](reports/figures/regional_food_price_trends.png)
![Regional Average Food Prices](reports/figures/regional_average_food_prices.png)
![Top 10 Regions by Projected Food Prices](reports/figures/top_10_regions_projected_food_prices.png)


---


# Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/PH_food_price_intelligence.git
```

Navigate into the project directory:

```bash
cd PH_food_price_intelligence
```

---

## Install Libraries

Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
```

---

## Reproducibility

The project workflow is organized into sequential Jupyter notebooks, covering data preparation, exploratory data analysis, feature engineering, model development, forecasting, and regional intelligence generation.

The notebooks are designed to be executed in order to reproduce the complete forecasting pipeline.
