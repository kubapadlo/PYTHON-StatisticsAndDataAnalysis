# 🏠 California Housing: Statistical Analysis & Regression Modeling

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Latest-orange.svg)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Latest-red.svg)](https://pandas.pydata.org/)

## 📝 Project Overview
This project focuses on a comprehensive analysis of the factors influencing median house values in California. Using the California Housing Dataset, I conducted the full data science workflow: from **Feature Engineering** and **Statistical Hypothesis Testing** to building and interpreting a **Linear Regression Model**.
---

## 🛠️ Tech Stack
*   **Language:** Python
*   **Data Analysis:** `Pandas`, `NumPy`
*   **Visualization:** `Matplotlib`, `Seaborn`, `OpenCV`
*   **Statistics & ML:** `Scikit-learn`, `SciPy` 

---

## 🚀 Key Project Stages

### 1. Data Preparation & Feature Engineering
*   **Feature Engineering:** Transformed the continuous variable `HouseAge` into categorical bins (`New`, `Middle-aged`, `Old`).
*   **Data Cleaning:** Detected and removed significant outliers in `AveRooms` and `MedInc` variables to improve model stability.
*   **Encoding:** Applied **One-Hot Encoding** to categorical variables to make them compatible with the regression model.

### 2. Exploratory Data Analysis (EDA)
*   Analyzed distributions using histograms and **Boxplots**.
*   Examined feature relationships via a **Correlation Matrix (Heatmap)**.
*   **Geographic Visualization:** Created a price map based on Longitude and Latitude.

### 3. Statistical Verification
*   **Shapiro-Wilk Test:** Formally tested the normality of the dependent variable's distribution.
*   **Q-Q Plots (Quantile-Quantile):** Visually verified normality assumptions.
*   Concluded that the price distribution exhibits significant right-side skewness.

### 4. Modeling & Interpretation
*   Built and trained a **Linear Regression** model.
*   **Coefficient Interpretation:** Analyzed the weight of variables like income (`MedInc`) and the counter-intuitive impact of the number of rooms (`AveRooms`) when compared to the number of bedrooms.

---
