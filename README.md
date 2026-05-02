# 📈 AI-Based Financial Time Series Forecasting using LSTM

This project uses a Long Short-Term Memory (LSTM) deep learning model to predict the next-day closing price of stocks based on historical time series data. It focuses on learning sequential patterns from past stock prices to make accurate future predictions.

---

## 🚀 Features

- Time series forecasting using LSTM (Deep Learning)
- Predicts next-day closing stock price
- Uses historical stock data (Open, High, Low, Close, Volume)
- Data preprocessing with normalization (MinMaxScaler)
- Sequence generation using sliding window technique
- Model evaluation using MAE, MSE, RMSE
- Real-time next-day price prediction

---

## 🛠️ Tech Stack

- Python  
- TensorFlow / Keras  
- NumPy  
- Pandas  
- Matplotlib  
- Scikit-learn  

---

## 📂 Dataset

The dataset contains historical stock data with the following columns:

- Date  
- Open  
- High  
- Low  
- Close  
- Volume  

👉 Only the **Close price** is used for prediction.

---

## ⚙️ How It Works

### 1. Data Preprocessing
- Sort data by date
- Normalize values using MinMaxScaler (0–1 range)

### 2. Sequence Generation
- Uses last **10 days** data to predict next day price
- Sliding window technique is applied

### 3. Model Architecture
- LSTM Layer (50 units, return sequences)
- Dropout (0.2)
- LSTM Layer (50 units)
- Dropout (0.2)
- Dense Layer (25 neurons)
- Output Layer (1 neuron)

### 4. Training
- Loss Function: Mean Squared Error (MSE)
- Epochs: 60
- Batch Size: 16

### 5. Prediction
- Model predicts scaled values
- Converted back to real prices using inverse scaling

---

## 📊 Evaluation Metrics

- MAE (Mean Absolute Error)
- MSE (Mean Squared Error)
- RMSE (Root Mean Squared Error)

---

## ▶️ Usage

```bash
python your_script_name.py
```

## 📈 Output
- Predicted next-day closing price
- Accuracy and loss graphs
- Evaluation metrics
- 🔮 Future Improvements
- Use multiple features (Open, High, Low, Volume)
- Apply advanced models (GRU, Transformer)
- Hyperparameter tuning
- Deploy as web application

## 👨‍💻 Author

- Rahul Shirke
