# House-Prices-Prediction-
House Price Prediction Using Machine Learning

📌 Project Overview

This project aims to predict house prices using machine learning techniques, focusing on linear regression as a primary model.

The project employs professional data processing, model building, and performance evaluation using cross-validation and RMSE.

 ---

🎯 Problem Statement

Predict the price of a house based on a set of property characteristics, including:

Numerical characteristics (e.g., size, number of rooms, etc.)

Descriptive/Textual characteristics (e.g., air conditioning, furniture, etc.)

---

📂 Dataset

File used: Housing.csv

Contains property data including:

Numerical variables

Categorical variables

Objective variable: price

---

🧠 Models Used

1. Linear Regression

As a simple and easy-to-interpret model

---

⚙️ Data Preprocessing

Preprocessing was performed using Scikit-learn Pipelines:

Separate the characteristics from the objective variable

Define the columns:

Numerical Columns

Categorical Columns

Encode the text data using:

OneHotEncoder

Pass the numerical data unchanged

Use ColumnTransformer to merge  Steps

---

🔁 Model Evaluation

Models were evaluated using:

K-Fold Cross Validation (number of folds = 5)

RMSE (Root Mean Squared Error) as a performance metric

Using:

scoring = "neg_root_mean_squared_error"

---

🧪 Workflow Summary

1. Data Loading

2. Initial Data Exploration (EDA)

3. Data Segmentation into Features and Targets

4. Preprocessing (Encoding)

5. Pipeline Construction

6. Model Training

7. Performance Evaluation using Cross Validation

8. Comparing Results Between Models

---

🛠 Tools & Libraries

Python

Pandas

NumPy

Scikit-learn

Pipelines & ColumnTransformer

---

📊 Results

The  total model accuracy is 108
