# 📈 Netflix Stock Price Prediction – Data Analyst Project

## 📌 Project Overview  
This project focuses on analyzing and predicting **Netflix (NFLX)** stock prices using historical market data. The objective is to apply data analysis, time-series techniques, and machine learning models to understand stock behavior and generate predictive insights.

This project demonstrates an end-to-end data analytics workflow — from raw data processing to model evaluation.

---

## 🎯 Objectives  

- Analyze historical Netflix stock data  
- Perform exploratory data analysis (EDA)  
- Identify trends, seasonality, and volatility  
- Build predictive models for stock price forecasting  
- Evaluate model performance using regression metrics  
- Generate meaningful analytical insights  

---

## 🗂 Dataset  

**Source:**  Kaggle  
**Company:** Netflix (NFLX)  

**Features Included:**
- Date  
- Open  
- High  
- Low  
- Close  
- Adjusted Close  
- Volume  

---

## 🛠️ Tools & Technologies  

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  
- Jupyter Notebook  

---

## 🔎 Project Workflow  

### 1️⃣ Data Collection  
Imported historical Netflix stock data in CSV format.

### 2️⃣ Data Cleaning  
- Checked and handled missing values  
- Converted date column to datetime format  
- Sorted data chronologically  
- Verified data consistency  

### 3️⃣ Exploratory Data Analysis (EDA)  
- Visualized closing price trends  
- Calculated moving averages (50-day, 100-day)  
- Analyzed stock volatility  
- Studied trading volume patterns  

### 4️⃣ Feature Engineering  
- Rolling averages  
- Daily returns calculation  
- Lag features creation  
- Time-based train-test split  

### 5️⃣ Model Building  

Implemented the following models:

- Linear Regression  
- Random Forest Regressor  
- (Optional) LSTM for advanced time-series forecasting  

### 6️⃣ Model Evaluation  

Evaluation metrics used:

- Mean Absolute Error (MAE)  
- Mean Squared Error (MSE)  
- Root Mean Squared Error (RMSE)  
- R² Score  

---

## 📊 Results  

- The model successfully captured overall price trends.  
- Prediction accuracy varies during high-volatility periods.  
- Tree-based models showed improved short-term performance compared to linear models.  

> ⚠️ Disclaimer: Stock markets are highly volatile. This project is for educational and analytical purposes only and should not be used for real investment decisions.

---

## 📈 Sample Visualizations  

- Closing price trend graph  
- Moving average crossover analysis  
- Actual vs Predicted price comparison  

---

## 🚀 How to Run the Project  

```bash
# Clone the repository
git clone https://github.com/your-username/netflix-stock-price-prediction.git

# Navigate into the project directory
cd netflix-stock-price-prediction

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter Notebook
jupyter notebook
