# Statistical Analysis of Ride Demand Patterns in New York City

**Statistical Models and Computing**

---

# Project Overview

This project analyzes ride demand patterns in New York City using ride-sharing trip data and weather data. The objective is to understand the major factors associated with ride demand, identify surge-like demand regimes, evaluate the relationship between price and demand, and assess the robustness of the estimated relationships.

The analysis combines statistical modeling and machine learning techniques including:

* Exploratory Data Analysis (EDA)
* Multiple Linear Regression
* Principal Component Analysis (PCA)
* Expectation-Maximization (EM) Clustering
* Interaction Regression Models
* Propensity Score Matching (PSM)
* Bootstrap Resampling

---

# Research Questions

1. What factors drive ride demand in New York City?
2. When do surge-like demand patterns occur?
3. How does price affect ride demand?
4. How confident can we be about the estimated relationship between price and demand?

---

# Dataset Sources

## 1. NYC TLC Ride Data

Source:
https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

Contains:

* Pickup/dropoff timestamps
* Trip distance and duration
* Fare information
* Location information
* Payment details

## 2. NOAA Weather Data

Source:
https://www.ncei.noaa.gov/cdo-web/

Contains:

* Temperature
* Rainfall
* Snowfall
* Wind-related measurements

---

# Folder Structure (main files)

```text

Ride_demand/
│   ├── cleaning.Rmd
│   ├── EDA.Rmd
│   ├── Regression.Rmd
│   ├── EMCluster.Rmd
│   ├── EMValidation.Rmd
│   ├── modelComparison.Rmd
│   ├── causal_inference.Rmd
│   ├── bootstrap_confidence.Rmd
│
├── data/
│   ├── 4254465.csv
│
└── README.md
```

---

# Software Requirements

The project was developed using:

* R
* RStudio

---

# Main R Packages Used

* tidyverse
* dplyr
* ggplot2
* lubridate
* mclust
* MatchIt
* boot
* broom
* tidyr

---

# How to Run the Project

1. Open the project folder in RStudio.
2. Install required packages if not already installed.
3. Run the R Markdown files in the following order:

```text
1. cleaning.Rmd
2. EDA.Rmd
3. Regression.Rmd
4. EMCluster.Rmd
5. EMValidation.Rmd
6. modelComparison.Rmd
7. causal_inference.Rmd
8. bootstrap_confidence.Rmd
```

4. Generated outputs and plots will appear in the corresponding folders.

---

# Notes

* All preprocessing, feature engineering, modeling, and visualization steps are reproducible using the provided codebase.
* The analysis is based on observational transportation data and should not be interpreted as establishing definitive experimental causality.
* The original raw TLC dataset (fhvhv_tripdata_2026-01.csv) is excluded from the GitHub repository due to GitHub file size limitations and can be downloaded directly from the NYC TLC website.

---

# Key Highlights

- Analyzed 20M+ NYC ride-sharing records
- Built EM clustering models to identify surge-like demand regimes
- Applied causal-style regression and Propensity Score Matching (PSM)
- Evaluated uncertainty using bootstrap confidence analysis
- Achieved improved model performance using demand-regime interaction models

---

# Project Summary

The results show that ride demand in New York City follows distinct temporal and behavioural demand regimes influenced by time-of-day patterns, weather conditions, and pricing dynamics. EM clustering significantly improved the understanding of surge-like demand states, while regression and bootstrap analysis provided insight into the stability and variability of price-demand relationships.

These findings can help improve:

* demand forecasting,
* surge pricing strategies,
* driver allocation,
* and operational planning for ride-sharing platforms.
