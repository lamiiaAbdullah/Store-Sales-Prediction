# 🛒 Store Sales Prediction | Machine Learning Project

A machine learning project that predicts store sales across multiple locations using historical data, oil prices, holiday events, and transaction records.

## 📌 Project Overview
Built as part of the Machine Learning course (CS4552). The goal is to forecast store sales accurately to help optimize inventory management, staff scheduling, and financial planning.

## 🎯 Problem Statement
Predict store sales while accounting for multiple influencing factors:
- Historical sales data
- Store-specific information
- Oil prices
- Holiday and event data
- Transaction records

## 📊 Datasets
| File | Description |
|------|-------------|
| `train.csv` | Historical sales data |
| `test.csv` | Prediction target dataset |
| `stores.csv` | Store type and cluster info |
| `oil.csv` | Daily oil prices |
| `transactions.csv` | Transactions per store per date |
| `holidays_events.csv` | Holiday and event information |

## 🤖 Models Used
- Random Forest Regressor
- XGBoost Regressor
- LightGBM Regressor
- Ensemble approach for improved accuracy

## 📈 Evaluation Metrics
- RMSE (Root Mean Square Error) — primary metric
- R² (R-squared)
- MAE (Mean Absolute Error)
- MAPE (Mean Absolute Percentage Error)

## 🛠️ Technologies Used
- Python 3.9
- Pandas, NumPy
- Scikit-learn
- XGBoost, LightGBM
- Matplotlib, Seaborn
- Jupyter Notebook

## 📥 Data
Download the dataset from [Kaggle](https://www.kaggle.com/) and place the CSV files in the project directory.

## 🚀 How to Run

**Option 1 — pip**
```bash
pip install -r requirements.txt
jupyter notebook store_sales_analysis.ipynb
```

**Option 2 — conda**
```bash
conda env create -f environment.yml
conda activate store_sales_env
jupyter notebook store_sales_analysis.ipynb
```
