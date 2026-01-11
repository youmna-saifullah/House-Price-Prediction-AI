# AI/ML Internship | DeveloperHub

**Author:** Youmna Saifullah

**Task 6:** House Price Prediction (Advanced Regression)

---

## 📝 Project Overview

This project focuses on **Advanced Regression** to predict real estate prices based on property and neighborhood features. As part of my internship at **DeveloperHub**, I developed a pipeline to estimate house values using metrics like area income, house age, and population. I compared the effectiveness of Linear Regression, Random Forest, and Gradient Boosting to ensure the highest accuracy.

## 🎯 Task Objective

* **Data Cleaning:** Processed the USA Housing dataset, handling features and dropping non-numeric identifiers (Addresses).
* **Exploratory Data Analysis (EDA):** Visualized feature relationships, discovering that **Area Income** is the strongest predictor of price ($0.64$ correlation).
* **Feature Scaling:** Applied Standard Scaling to normalize varied units (e.g., thousands in income vs. single units in bedrooms).
* **Model Comparison:** Evaluated **Linear Regression**, **Random Forest**, and **Gradient Boosting** to identify the most reliable algorithm.
* **Evaluation & Persistence:** Measured performance using **MAE** and **RMSE**, and implemented model saving (Pickling) for future use.

## 📊 Dataset Description

The dataset consists of 5 numerical features and 1 target variable (Price).

| Column | Meaning | Why it matters for Prediction |
| --- | --- | --- |
| **Avg. Area Income** | Mean income of the neighborhood. | High wealth areas directly correlate with higher property values. |
| **House Age** | Average age of homes in the area. | Indicates established neighborhood value and historical trends. |
| **Number of Rooms** | Total rooms in the property. | Primary indicator of house size and functional capacity. |
| **Area Population** | Number of residents in the locality. | Reflects housing demand and market density. |
| **Price** | Market value of the house. | **Main Target.** The variable we are training the model to predict. |



## 🛠️ Tech Stack

* **Language:** Python
* **Libraries:** Pandas, Scikit-learn, Matplotlib, Seaborn, Joblib
* **Algorithms:** Linear Regression, Gradient Boosting, Random Forest

## 💡 Key Insights

* **Model Performance:** **Linear Regression** surprisingly outperformed complex models with an **$R^2$ score of 0.918**, proving a strong linear relationship in this data.
* **Error Analysis:** Achieved a Mean Absolute Error (MAE) of ~$80,879, indicating high reliability given the million-dollar scale of the properties.
* **The Scaler Factor:** Using `StandardScaler` was essential to prevent the model from being biased toward the high-digit "Income" feature.
* **Efficiency:** Implemented `joblib` to save the model and scaler, allowing for instant deployment without retraining.

---

## 🏠 Interactive House Price Calculator
I developed a user-friendly function `predict_my_house()` that allows users to input specific neighborhood data to receive an instant AI-generated price estimate.

---
**Organization:** DeveloperHub  
**Task Number:** 06