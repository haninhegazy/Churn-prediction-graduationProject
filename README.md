# 📊 Customer Churn Prediction System

## 📝 Project Overview
This project focuses on predicting customer churn for a large-scale service provider using a dataset of over **440,000 customers**. The goal is to identify customers at high risk of leaving the service to enable proactive retention strategies.

## 🛠️ Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Scikit-learn, LightGBM, Matplotlib, Seaborn.[cite: 1]
- **Deployment:** Gradio (Web UI).[cite: 1]

## 🚀 Key Implementation Steps

### 1. Data Cleaning & Exploration
- Handled missing values and removed irrelevant features like `CustomerID`.[cite: 1]
- Conducted exploratory data analysis to understand churn patterns.[cite: 1]

### 2. Preprocessing & Scaling
- **Categorical Encoding:** Converted features like `Gender`, `Subscription Type`, and `Contract Length` into numerical format.[cite: 1]
- **Feature Scaling:** Applied `StandardScaler` to ensure numerical features are on the same scale for better model performance.[cite: 1]

### 3. Feature Engineering (The Accuracy Booster)
Created new logical features to help the model capture complex patterns:[cite: 1]
- **Risk Score:** Combining support calls and payment delays.[cite: 1]
- **Loyalty Ratio:** Relationship between tenure and last interaction.[cite: 1]

### 4. Modeling
- Used **LightGBM Classifier**, which is highly optimized for large datasets and provides superior accuracy compared to traditional models.[cite: 1]

## 📈 Results
- **Validation Accuracy:** ~99%+ (Depending on your final run).[cite: 1]
- **Key Insight:** Customer support interaction and payment delays were the strongest predictors of churn.[cite: 1]

## 💻 Bonus: Live Demo (Gradio UI)
The project includes a web-based interface where you can input customer data and get real-time churn predictions.[cite: 1]
