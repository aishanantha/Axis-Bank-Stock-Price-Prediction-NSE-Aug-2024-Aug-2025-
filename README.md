
# Axis Bank Stock Price Prediction (NSE, Aug 2024 – Aug 2025)

This repository contains an end‑to‑end time series modeling project to predict Axis Bank’s daily stock closing prices on the National Stock Exchange (NSE) using data from August 2024 to August 2025.

## Project Overview

- Ticker: AXISBANK (NSE).
- Period: 04‑Aug‑2024 to 04‑Aug‑2025 (1 year of daily data).
- Goal: Build a data‑driven model that can forecast short‑term Axis Bank stock prices and help understand recent price trends and volatility.
- Files:
  - `Axis Bank Stock Prediction.ipynb` – main Jupyter notebook with all analysis and modeling.
  - `Quote-Equity-AXISBANK-EQ-04-08-2024-to-04-08-2025.csv` – historical price data downloaded from NSE / broker data source. [web:3][web:4]

## Data Description

The CSV contains typical daily equity OHLCV columns such as:

- Date: Trading date.
- Open, High, Low, Close: Daily price levels.
- Last / Prev Close: Last traded price and previous close.
- Volume: Number of shares traded.
- Turnover: Total traded value.

In the notebook, the data is loaded into a Pandas DataFrame, dates are parsed to a proper datetime index, and rows with missing or non‑trading days are handled before modeling. [web:5][web:6]

## Feature Engineering

Common time‑series features created in the notebook include:

- Lag features: Previous day(s) close prices (e.g., `Close(t-1)`, `Close(t-2)`).
- Moving averages: Short‑term and medium‑term SMAs/EMAs (e.g., 5‑day, 10‑day, 20‑day) to capture trend.
- Volatility measures: Rolling standard deviation and daily returns.
- Technical indicators: Simple indicators such as RSI, MACD, or Bollinger Bands (if implemented in the notebook). [web:7][web:8]

These features are combined into a modeling dataset where the target variable is the next day’s closing price (or next‑step return), and the features are historical prices and indicators.

## Modeling Approach

Typical models explored in this kind of project include:

- Baseline: Naive “tomorrow = today’s close” and simple moving‑average forecasts.
- Machine learning regressors: Linear Regression, Random Forest, Gradient Boosting, or XGBoost on tabular features.
- Deep learning (optional): LSTM/GRU networks treating the data as a time series sequence. [web:9][web:10]

The notebook splits the data into train and test sets using a time‑based split, trains the selected model(s), and evaluates performance
