# Gold Price Forecasting & News Risk Dashboard

An AI-powered financial analytics dashboard that combines Machine Learning, Deep Learning, Natural Language Processing (NLP), and Large Language Models (LLMs) to forecast 7-day gold prices and analyze live financial news sentiment.

---

## Dashboard Preview

### Market Snapshot and Gold Price Trend

![Market Snapshot](https://raw.githubusercontent.com/anamikasharma20/Gold-forecasting/main/assets./dashboard_market_snapshot.png)

### 7-Day Gold Price Forecast

![Gold Forecast](https://raw.githubusercontent.com/anamikasharma20/Gold-forecasting/main/assets./dashboard_forecast.png)

### Live News Sentiment and Recommendation

![News Sentiment](https://raw.githubusercontent.com/anamikasharma20/Gold-forecasting/main/assets./dashboard_news_sentiment.png)

---

## Project Overview

This project combines historical gold market data with live financial news sentiment to provide short-term price forecasts and risk-aware market insights.

A return-based LSTM model predicts future gold prices, while an LLM-powered NLP layer analyzes financial news and identifies potential market risks.

---

## Key Features

- 7-day gold price forecasting using LSTM.
- Historical gold price and trend analysis.
- Financial feature engineering.
- NLP-based financial news sentiment analysis.
- LLM-powered market risk assessment.
- Baseline and deep learning model comparison.
- Interactive dashboard and data visualization.
- Combined forecasting and sentiment-based market signals.

---

## Technical Concepts

| Domain | Concepts |
|---|---|
| Machine Learning | Regression, Baseline Modeling |
| Deep Learning | LSTM, Sequential Modeling |
| NLP | Sentiment Analysis, Text Analysis |
| Generative AI | Large Language Models (LLMs) |
| Data Analysis | Exploratory Data Analysis |
| Data Preprocessing | Data Cleaning, Feature Scaling |
| Feature Engineering | Moving Averages, Volatility, Momentum |
| Time-Series Analysis | Trend Analysis, Return Forecasting |
| Model Evaluation | MAE, RMSE, MAPE, R² |
| Data Visualization | Interactive Charts and Trends |

---

## Project Workflow

```mermaid
flowchart TD
    A[Historical Gold Data] --> B[Data Preprocessing]
    B --> C[Feature Engineering]
    C --> D[LSTM Model]
    D --> E[7-Day Price Forecast]

    F[Live Financial News] --> G[LLM Analysis]
    G --> H[NLP and Sentiment Analysis]

    E --> I[Combined Market Risk Signal]
    H --> I
    I --> J[Streamlit Dashboard]
```

---

## Model Performance

| Model | MAE | RMSE | MAPE | R² |
|---|---:|---:|---:|---:|
| Naive Baseline | 167.19 | 217.40 | 3.75% | 0.786 |
| Return-Based LSTM | 160.79 | 213.36 | 3.60% | 0.794 |

The LSTM model outperformed the naive baseline across all reported evaluation metrics, demonstrating its ability to capture short-term patterns in historical gold prices.

---

## NLP & LLM Analysis

The NLP layer analyzes financial news to identify:

- Gold market sentiment
- Inflation risk
- Interest rate risk
- Dollar pressure
- Geopolitical uncertainty
- Safe-haven demand
- Overall market risk

These insights are combined with the LSTM forecast to provide additional market context and risk-aware recommendations.

---

## Tools & Technologies

- Python
- Machine Learning
- Deep Learning
- LSTM
- Natural Language Processing
- Large Language Models
- Streamlit
- GitHub

---

## Applications

- Commodity price forecasting
- Financial market analysis
- Automated news sentiment analysis
- Market risk monitoring
- Procurement decision support

---

## Disclaimer

This project is developed for educational and analytical purposes only. The forecasts and market signals are not intended as financial or investment advice.
