# 🌧️ Rain Prediction in Australia using Logistic Regression

## 📖 Project Overview
This project aims to predict whether it will rain **tomorrow** in Australia based on historical weather data.
The model uses **Logistic Regression** and explores the impact of changing the **classification threshold** on model performance.

The project focuses on:
- Binary classification
- Threshold tuning
- Confusion Matrix analysis
- Model evaluation metrics

---

## 🧠 Problem Statement
Weather prediction is a critical task for agriculture, transportation, and disaster management.
In this project, we attempt to answer the question:

> **Will it rain tomorrow? (Yes / No)**

Using historical weather features such as temperature, humidity, wind speed, and pressure.

---

## 📊 Dataset
- **Source:** Australian Weather Dataset
- **Target Variable:** `RainTomorrow`
- **Classes:**
  - `Yes` → Rain expected
  - `No` → No rain

---

## ⚙️ Technologies & Libraries
- Python 🐍
- NumPy
- Pandas
- Scikit-learn
- Matplotlib / Seaborn
- Jupyter Notebook

---

## 🧪 Model Used
### Logistic Regression
- Suitable for binary classification
- Outputs probability estimates
- Easy to interpret
- Efficient for baseline modeling

---

## 🎯 Threshold Tuning
Instead of using the default threshold (0.5), the model evaluates multiple thresholds:

```python
thresholds = [0.1, 0.2, 0.3, 0.4]
