# 📈 LSTM Time Series Stock Price Prediction

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?logo=tensorflow)](https://www.tensorflow.org/)
[![Keras](https://img.shields.io/badge/Keras-Deep%20Learning-red?logo=keras)](https://keras.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> A deep learning project that implements an **LSTM (Long Short-Term Memory)** neural network to model and predict stock price movements using historical time-series data. The model is trained on sequential financial data and evaluated through **multi-step forecasting** with detailed comparison of predicted vs. actual prices.

---

## 🧠 Project Overview

Stock prices are highly sequential in nature — past values influence future trends. This project leverages **LSTM networks**, a type of Recurrent Neural Network (RNN) specifically designed to learn long-term dependencies in sequential data, making them well-suited for financial time-series forecasting.

The model is trained on historical stock data, learns temporal patterns, and forecasts future price values across multiple time steps — going beyond single-step prediction to evaluate real-world forecasting capability.

---

## 🚀 Key Features

- **LSTM-based deep learning model** for time-series forecasting
- **Multi-step forecasting** — predicts multiple future time steps, not just the next one
- **Configurable architecture** via `config.json` — change model parameters without touching code
- **Data preprocessing pipeline** — normalization, sequence generation, train/test splitting
- **Visual evaluation** — plots of predicted vs. actual stock prices for intuitive model assessment
- **Modular codebase** — clean separation of data, core logic, and execution scripts

---

## 🗂️ Project Structure

```
lstm-time-series-stock-prediction/
│
├── DATA/                   # Historical stock price datasets (CSV)
├── core/                   # Core modules
│   ├── data_processor.py   # Data loading, preprocessing & sequence generation
│   ├── model.py            # LSTM model architecture definition & training
│   └── utils.py            # Helper functions for visualization & evaluation
│
├── config.json             # Model hyperparameters & configuration settings
├── run.py                  # Main entry point — trains model & generates predictions
└── README.md
```

---

## ⚙️ Configuration (`config.json`)

All key parameters are controlled through `config.json`:

```json
{
  "data": {
    "filename": "DATA/stock_data.csv",
    "columns": ["Close"],
    "sequence_length": 50,
    "train_test_split": 0.8
  },
  "model": {
    "layers": [
      {"type": "lstm", "neurons": 100, "return_seq": true},
      {"type": "lstm", "neurons": 100, "return_seq": false},
      {"type": "dense", "neurons": 1, "activation": "linear"}
    ],
    "dropout": 0.2,
    "loss": "mse",
    "optimizer": "adam"
  },
  "training": {
    "epochs": 50,
    "batch_size": 32
  }
}
```

---

## 🛠️ Tech Stack

| Category | Tools / Libraries |
|---|---|
| Language | Python 3.8+ |
| Deep Learning | TensorFlow, Keras |
| Data Processing | NumPy, Pandas |
| Visualization | Matplotlib, Seaborn |
| Configuration | JSON |

---

## 📦 Installation & Setup

### 1. Clone the repository
```bash
git clone https://github.com/AdityaRaj-08/lstm-time-series-stock-prediction.git
cd lstm-time-series-stock-prediction
```

### 2. Install dependencies
```bash
pip install tensorflow numpy pandas matplotlib seaborn scikit-learn
```

### 3. Add your stock data
Place your CSV file in the `DATA/` folder. The file should contain at minimum a `Close` price column with date index.

### 4. Run the model
```bash
python run.py
```

---

## 📊 Results

The model is evaluated using:
- **Mean Squared Error (MSE)** — measures average squared difference between predicted and actual values
- **Root Mean Squared Error (RMSE)** — interpretable in the same unit as the stock price
- **Multi-step forecast plot** — visual comparison of predicted vs. actual prices over the test period

---

## 🔮 Future Improvements

- [ ] Add support for multiple stock ticker inputs
- [ ] Integrate live data fetching via `yfinance` API
- [ ] Add attention mechanism to improve long-range dependency learning
- [ ] Deploy as a web app using Streamlit or Django
- [ ] Extend to multivariate forecasting (Open, High, Low, Volume)

---

## 👨‍💻 Author

**Aditya Raj**
M.Tech Aquacultural Engineering | IIT Kharagpur
GATE 2025 AIR 232 | Agricultural Engineering

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://www.linkedin.com/in/aditya-raj-a3b745359/)
[![GitHub](https://img.shields.io/badge/GitHub-AdityaRaj--08-black?logo=github)](https://github.com/AdityaRaj-08)

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
