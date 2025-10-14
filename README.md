

# 🌍 Port Shipment Cost Prediction

## 📘 Project Overview

This project predicts **shipping costs (in USD)** for international port shipments using **Machine Learning**.
It leverages factors such as **Origin Port**, **Destination Port**, **Container Size**, **Cargo Category**, and **Weight (tons)** to estimate shipment costs efficiently.

## ⚙️ Technologies Used

* Python
* Pandas, NumPy
* Scikit-learn
* Jupyter Notebook

## 🧠 Machine Learning Model

A **Linear Regression model** is implemented to analyze and predict shipping costs.
Categorical variables are encoded using **One-Hot Encoding**, and the model is evaluated with:

* **Mean Absolute Error (MAE)**
* **Root Mean Squared Error (RMSE)**
* **R² Score**

## 📊 Dataset

**File:** `Port_shipment.csv`
Contains shipment records including port details, container specifications, and shipping cost data.

## 🚀 How to Run

1. Clone the repository

   ```bash
   git clone https://github.com/<your-username>/Port_Shipment_Cost_Prediction.git
   cd Port_Shipment_Cost_Prediction
   ```
2. Install dependencies

   ```bash
   pip install -r requirements.txt
   ```
3. Run the notebook

   ```bash
   jupyter notebook CEP_regression.ipynb
   ```


