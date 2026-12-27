# Real-Time Crypto Analysis App

Exploratory analysis of cryptocurrency market data and a Streamlit app that estimates the Bitcoin (BTC) closing price with a Random Forest regression model.

> **Status:** the app’s predictions are not currently reliable, because it does not scale inputs the way the model expects. See [Known issues](#known-issues).

## Features

- Downloads five years of daily BTC, ETH, USDT and BNB data from Yahoo Finance using `yfinance`
- Explores prices, volumes, distributions and correlations
- Compares 10 regression algorithms
- Provides a Streamlit interface for entering market values and getting a BTC price estimate

The app takes values typed in by hand. It does not fetch live market data.

## Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

| Layer | Technology | Used for |
|---|---|---|
| Language | Python | App and notebook |
| Interface | Streamlit | Web app |
| Machine learning | scikit-learn 1.5.1 | Feature selection, scaling and regression |
| Data | yfinance, pandas, NumPy | Downloading and preparing market data |
| Visualization | Matplotlib, Seaborn | Exploratory analysis |
| Development | Jupyter Notebook | Analysis and training |
| Model storage | pickle | Saving the model and scaler |

## How it works

1. **Data:** daily closing price and volume for the four coins (1,826 rows, 9 October 2021 to 9 October 2026 in the saved notebook run).
2. **Target:** BTC closing price.
3. **Split:** random 80/20 train/test split.
4. **Feature selection:** `SelectKBest(k=4)` keeps USDT close, USDT volume, BNB close and BNB volume.
5. **Scaling:** `MinMaxScaler` maps these features to the 0–1 range.
6. **Model:** Random Forest with 100 trees.

## Model comparison

Results from the saved notebook run, on the test set:

| Model | R² | MSE |
|---|---|---|
| **Random Forest** | **0.929** | **6.26e7** |
| Gradient Boosting | 0.928 | 6.31e7 |
| K-Nearest Neighbors | 0.922 | 6.90e7 |
| Decision Tree | 0.865 | 1.19e8 |
| Lasso | 0.855 | 1.27e8 |
| Linear Regression | 0.855 | 1.27e8 |
| Ridge | 0.854 | 1.29e8 |
| Neural Network (MLP) | 0.379 | 5.47e8 |
| ElasticNet | 0.147 | 7.51e8 |
| Support Vector Regression | 0.012 | 8.69e8 |

These scores describe how well the model estimates BTC’s price from **same-day** values of other coins, using a random split. They do not measure the ability to forecast future prices.

## Project structure

```
├── app.py                        # Streamlit app
├── Bitcoinpriceprediction.ipynb  # Data collection, analysis and training
├── random_forest_model.pkl       # Trained model
└── scaler.pkl                    # Saved scaler (see Known issues)
```

## Getting started

### Prerequisites

- Python 3
- Git

### Installation

```bash
git clone https://github.com/PramodKasar/Real-Time-Crypto-Analysis-App.git
cd Real-Time-Crypto-Analysis-App

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install streamlit pandas scikit-learn==1.5.1
```

The model was saved with scikit-learn 1.5.1. Other versions may warn or fail when loading it.

### Run the app

```bash
streamlit run app.py
```

Open the local address shown in the terminal (usually `http://localhost:8501`), enter the four values in the sidebar and click **Predict BTC Close Price**.

### Run the notebook

```bash
pip install notebook yfinance numpy matplotlib seaborn
jupyter notebook Bitcoinpriceprediction.ipynb
```

Running it again downloads newer data, so results will differ. It also overwrites both `.pkl` files.

## Known issues

- **Inputs are not scaled in the app.** The model was trained on 0–1 values, but `app.py` passes raw prices and volumes. Different realistic inputs can return the same prediction.
- **The saved scaler cannot fix this.** The notebook’s last code cell fits a new scaler on already-scaled data, so `scaler.pkl` leaves values unchanged.

To fix both:

1. In the notebook’s last code cell, remove `scaler = MinMaxScaler()` and the two lines that call `fit_transform` and `transform`, so the original fitted scaler is saved.
2. Run the whole notebook from the top.
3. In `app.py`, load `scaler.pkl` and predict with `model_rf.predict(scaler.transform(input_data.values))`.

## Possible improvements

- Fetch current values automatically with `yfinance`
- Use a time-based train/test split and lagged features for real forecasting
- Use a regression scoring function such as `f_regression` for feature selection
- Add a `requirements.txt`

## Disclaimer

This project is for learning purposes only and is not financial advice.
