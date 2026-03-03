# 📊 Linear Regression Project – Customer Spending Prediction

## 🚀 Overview

Built a **Multiple Linear Regression model** to predict customer yearly spending based on engagement metrics from an e-commerce dataset.

This project demonstrates an end-to-end Machine Learning workflow:

- Data Cleaning  
- Exploratory Data Analysis (EDA)  
- Model Training  
- Evaluation & Interpretation  

---

## 📁 Dataset

**Ecommerce Customers Dataset**

### Features:
- Avg. Session Length  
- Time on App  
- Time on Website  
- Length of Membership  

**Target Variable:**  
- Yearly Amount Spent  

---

## 🧠 Problem Type

- Supervised Learning  
- Regression (Continuous Output Prediction)

---

## ⚙️ Model Implementation

- Train-Test Split: 70:30  
- `random_state = 42` (for reproducibility)  
- Model: `LinearRegression` from Scikit-learn  

```python
from sklearn.linear_model import LinearRegression
```
---


## 📈 Evaluation Metrics

- **MAE (Mean Absolute Error)**  
- **MSE (Mean Squared Error)**  
- **R² Score**  

These metrics were used to evaluate prediction accuracy and measure how well the model explains variance in the target variable.

---

## 🔍 Key Insights

- **Length of Membership** has the strongest positive impact on yearly spending.  
- **Time on App** influences revenue more than **Time on Website**.  
- Website engagement contributes comparatively less to overall spending.  

---

## 💡 Business Recommendations

- Improve mobile app experience  
- Focus on long-term customer retention strategies  

---

## 🛠️ Tech Stack

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## 📂 Project Structure

```
├── LinearReg.ipynb  
├── Ecommerce Customers.csv  
└── README.md  
```

---

## 🎯 What This Project Demonstrates

✔ Understanding of Linear Regression  
✔ EDA & Feature Relationship Analysis  
✔ Model Evaluation Techniques  
✔ Business-Oriented Insight Generation  

---

## 👩‍💻 Author

**Radha Kumari**  
B.Tech | Machine Learning Enthusiast  
