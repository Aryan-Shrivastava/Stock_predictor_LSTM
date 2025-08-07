
# Stock Price Prediction using LSTM and PyTorch

This project demonstrates how to build and train a Long Short-Term Memory (LSTM) neural network to predict stock prices using historical data fetched from Yahoo Finance. The model is built using PyTorch and is trained to predict the next-day closing price of a stock (e.g., Apple Inc. - AAPL) based on the past 100 days of closing prices.

---

## 📁 Project Structure

```bash
├── stock_prediction_lstm.py      # Main Python script for training and evaluation
├── README.md                     # Project documentation
```

---

## 🚀 Features

* Downloads historical stock data using `yfinance`
* Preprocesses the data using `StandardScaler`
* Prepares sliding window sequences for LSTM input
* Implements an LSTM model with PyTorch
* Trains the model and evaluates using RMSE
* Plots actual vs. predicted prices and prediction error

---

## 📦 Dependencies

Ensure you have the following packages installed:

```bash
pip install numpy pandas matplotlib yfinance torch scikit-learn
```

---

## 🧠 Model Architecture

* **Model**: LSTM (Long Short-Term Memory)
* **Input Size**: 1 (normalized closing price)
* **Hidden Size**: 32
* **Layers**: 2
* **Dropout**: 0.2
* **Output Size**: 1 (next day's price)

---

## 🔄 Data Flow

1. **Download** stock data from 2020-01-01 to the present using `yfinance`
2. **Normalize** the closing prices using `StandardScaler`
3. **Prepare** sequences of 100 timesteps for supervised learning
4. **Split** the data into 80% training and 20% testing
5. **Train** the model using MSE loss and `Adam` optimizer
6. **Predict** on test data and calculate RMSE
7. **Visualize** predictions vs. actual prices and errors

---

## 📈 Sample Output

The script will print the loss during training at intervals and finally output:

```
RMSE on training data: 3.5142
RMSE on test data:     7.8681
```

Followed by a plot comparing actual and predicted stock prices, and a subplot for prediction errors.

---

## 📝 Notes

* The model uses only the closing price. More features (e.g., volume, open, high/low) could improve performance.
* LSTM is a strong choice for time series problems, but performance may vary by stock and time range.
* Try experimenting with model parameters (e.g., hidden size, layers, learning rate) for better results.

---

## 🧪 Example Usage

To run the project:

```bash
python stock_prediction_lstm.py
```

You can change the stock ticker by modifying:

```python
ticker = "AAPL"
```

---

## 🛠 Technologies Used

* Python
* PyTorch
* yFinance
* Scikit-learn
* Matplotlib
* Pandas & NumPy

---
