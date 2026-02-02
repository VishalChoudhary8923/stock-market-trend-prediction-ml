# 📈 Stock Market Trend Prediction using Machine Learning

## 📌 Project Overview
This project focuses on predicting the **daily market trend (Up / Down)** of a major Indian stock market index using historical stock price data and machine learning classification models.

The project is developed as part of the **Machine Learning Algorithm Using Python (MLAP)** course assignment and follows a complete end-to-end workflow including **data collection, preprocessing, exploratory data analysis (EDA), feature engineering, correlation analysis, model building, and performance comparison**.

The entire implementation is done using **Python in a Jupyter Notebook** environment.

---

## 🧠 Problem Statement
Stock markets exhibit high volatility and are influenced by multiple factors.  
The objective of this project is to:

- Analyze historical price movements of an index and selected stocks  
- Create a binary target variable representing market direction (Up / Down)  
- Build and evaluate multiple machine learning models  
- Identify the best-performing model for predicting market trend  

---

## 📂 Dataset Description

- **Data Source:** Yahoo Finance (via `yfinance`)
- **Index Used:** NIFTY / SENSEX (as per assignment)
- **Number of Stocks:** 10  
  - 4 Large-Cap  
  - 3 Mid-Cap  
  - 3 Small-Cap  
- **Time Period:** Historical daily data (multiple years)

### Variables Used
- Close Prices
- Daily Returns
- Market Direction (`UpDown`) – Target Variable

---

## ⚙️ Tools & Technologies
- **Programming Language:** Python
- **Libraries:**
  - NumPy
  - Pandas
  - Matplotlib
  - Seaborn
  - Scikit-learn
  - yfinance
- **Environment:** Jupyter Notebook / Google Colab

---

## 🔍 Data Preprocessing Steps

1. Imported index and stock price data using `yfinance`
2. Created a consolidated DataFrame of **Close Prices**
3. Checked dataset structure using `info()`
4. Identified and handled missing values using `dropna()`
5. Calculated **daily percentage returns** for index and stocks
6. Removed NaN values generated due to return calculation
7. Created a new binary variable **`UpDown`** using index returns:
   - `1` → Market Up
   - `0` → Market Down
8. Removed index return column after creating the dependent variable

---

## 📊 Exploratory Data Analysis (EDA)

### Statistical Analysis
- Calculated **average returns** of each stock based on market direction
- Calculated **median returns** of each stock based on market direction

### Visual Analysis
- Boxplots for all 10 stock returns
- Scatter plots for all 10 stock returns
- Correlation matrix for stock returns
- Heatmap visualization to identify relationships between stocks

### Key Observations
- Sector-wise clustering observed among stocks
- Certain stocks show higher volatility during downward market movements
- Correlation analysis helps understand diversification effects

---

## 🤖 Machine Learning Models Implemented

The dataset was split into **training and testing sets**, with `UpDown` as the dependent variable.

### Models Trained:
1. Logistic Regression  
2. Decision Tree Classifier  
3. Random Forest Classifier  
4. Gradient Boosting Classifier  
5. Naïve Bayes  
6. K-Nearest Neighbors (KNN)  

---

## 📈 Model Evaluation Metrics
Each model was evaluated using:
- Accuracy Score
- Confusion Matrix
- Classification Report (Precision, Recall, F1-Score)

---

## 🏆 Results & Model Comparison

| Model | Performance Summary |
|------|---------------------|
| Logistic Regression | Baseline performance |
| Decision Tree | Captures non-linearity but prone to overfitting |
| Random Forest | Best overall performance |
| Gradient Boosting | Strong accuracy and robustness |
| Naïve Bayes | Fast but assumes feature independence |
| KNN | Sensitive to data scaling and parameter choice |

### ✅ Best Performing Model
**Random Forest Classifier**
- Highest accuracy among all models
- Handles non-linear relationships effectively
- More stable compared to individual tree models

---

## ▶️ How to Run the Project

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/VishalChoudhary8923/stock-market-trend-prediction-ml
cd stock-market-trend-prediction-ml
```

## 📌 Conclusion

This project demonstrates the practical application of machine learning techniques in financial market analysis.
While stock markets cannot be predicted with absolute certainty, ensemble models like Random Forest and Gradient Boosting show strong potential in capturing market patterns.

The project emphasizes:

- Importance of data preprocessing and EDA

- Role of correlation analysis in financial data

- Comparative evaluation of multiple ML classifiers

## -🚀 Future Scope

- Inclusion of technical indicators (RSI, MACD, Moving Averages)

- Hyperparameter tuning using GridSearchCV

- Time-series models such as ARIMA or LSTM

- Deployment using Streamlit or Flask for real-time predictions
