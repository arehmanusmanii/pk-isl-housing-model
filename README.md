# 🏠 Pakistan House Price Predictor

This project is part of my **machine learning learning journey**, where I’m practicing how to use real data to predict **house prices in Pakistan**.
It’s based on a dataset of housing listings (from Zameen.com) and follows the early steps I’ve learned so far in Python and machine learning.

---

## 🎯 Purpose

This project isn’t meant to be advanced — it’s my way of **learning by doing**.
Through it, I’m practicing how to:

* Load and explore a dataset using **pandas**
* Filter data and work with **specific conditions** (like houses only from Islamabad)
* Split data into **training and validation sets**
* Train simple **machine learning models** (like Decision Tree and Random Forest)
* Understand how model accuracy and errors work

---

## 📊 Dataset

The dataset used is `zameen-updated.csv`, containing housing listings across different Pakistani cities.
Important columns include:

* `city` – city name
* `location` – area or neighborhood
* `area` – property size
* `bedrooms`, `baths` – house features
* `price` – target value to predict

---

## 🧠 What I’ve Learned So Far

Here’s what I actually know and practiced while making this notebook:

* Reading and displaying data with **pandas**
* Filtering data using `.loc[]` and logical conditions
* Selecting useful columns for a model
* Using `train_test_split()` to divide data
* Training models like **DecisionTreeRegressor** and **RandomForestRegressor**
* Calculating prediction accuracy using **Mean Absolute Error (MAE)**
* Understanding the difference between **overfitting** and **underfitting**

---

## ⚙️ Tools Used

* **Python 3**
* **pandas**
* **numpy**
* **scikit-learn**
* Jupyter Notebook / Kaggle Notebook environment

*(I haven’t learned data visualization or categorical encoding yet, but I’ll add them later as I progress.)*

---

## 🚀 How to Run

1. Open the notebook (`.ipynb`) file.
2. Make sure the dataset `zameen-updated.csv` is available in the correct path.
3. Run the notebook cells step-by-step to see how the data is filtered, split, and modeled.

---

## 🧩 Next Steps

As I continue learning, I plan to:

* Learn how to **visualize** data using Matplotlib
* Practice **encoding categorical features**
* Try **tuning model parameters** for better accuracy
