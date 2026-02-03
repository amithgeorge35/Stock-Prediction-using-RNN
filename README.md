# Stock Price Prediction Using RNN (LSTM)

## Overview
This project implements a **Recurrent Neural Network (RNN)** using **Long Short-Term Memory (LSTM)** layers to predict stock prices based on historical time-series data.  
The model learns temporal patterns in stock price movements and forecasts future prices using a sliding window approach.

---

## Project Highlights
- Built a **deep LSTM-based RNN** for time-series forecasting
- Used **historical stock price data** for training and testing
- Applied **data normalization** using MinMaxScaler
- Implemented **sequence-based learning** with a 60-day lookback window
- Visualized predicted vs actual stock prices

---

## Model Architecture
The neural network consists of:
- 4 stacked **LSTM layers** (50 units each)
- **Dropout layers** to prevent overfitting
- A fully connected **Dense output layer**
- Optimized using **Adam optimizer**
- Loss function: **Mean Squared Error (MSE)**

This architecture enables the model to capture both short-term and long-term dependencies in stock price movements.

---

## Dataset
- **Training Data**: Historical stock price data (CSV format)
- **Testing Data**: Separate CSV containing unseen stock prices
- The model uses the **Open price** column for prediction
- Data is scaled to the range **[0, 1]** before training

> ⚠️ Dataset files are not included in the repository.  
> You can use stock data downloaded from sources like Yahoo Finance, Alpha Vantage, or Kaggle.

---

## Methodology
1. Load historical stock price data
2. Normalize prices using MinMaxScaler
3. Create sequences of **60 time steps**
4. Train an LSTM-based RNN on historical data
5. Predict stock prices on unseen test data
6. Inverse-transform predictions to original scale
7. Plot predicted vs actual stock prices

---

## Results
- The LSTM model learns temporal dependencies in stock price data
- Predictions follow the general trend of actual stock prices
- Performance is evaluated visually and using Mean Squared Error

> Note: Stock markets are inherently volatile; this project is for **educational and experimental purposes** only.

---

## Files
- **SP.py** – Python script containing data preprocessing, model definition, training, prediction, and visualization
- **README.md** – Project documentation

---

## Requirements
- Python 3.x
- Required Python libraries:
  - numpy
  - pandas
  - matplotlib
  - scikit-learn
  - tensorflow / keras

Install dependencies using:
```bash
pip install numpy pandas matplotlib scikit-learn tensorflow
