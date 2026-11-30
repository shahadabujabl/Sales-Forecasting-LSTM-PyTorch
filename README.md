# Sales Forecasting Using LSTM with PyTorch

## 📌 Project Overview

This project focuses on predicting future sales using Deep Learning techniques, specifically Long Short-Term Memory (LSTM) neural networks implemented with PyTorch.

The model analyzes historical daily sales data to learn time-series patterns and forecast sales for the next 30 days.

## 🎯 Project Objectives

- Analyze historical sales data.
- Apply data preprocessing and normalization techniques.
- Build and train an LSTM deep learning model.
- Evaluate model performance using MAE and RMSE.
- Forecast sales for the next 30 days.

## 📂 Dataset

- **Source:** Kaggle
- **Dataset:** Store Sales - Time Series Forecasting
- **Data:** Historical store sales records.

## ⚙️ Project Workflow

1. Data Loading and Exploration
2. Data Cleaning and Preprocessing
3. Daily Sales Aggregation
4. Data Normalization using MinMaxScaler
5. Creating Time-Series Sequences (30-day lookback)
6. Building an LSTM Model
7. Model Training using PyTorch
8. Model Evaluation using MAE and RMSE
9. Generating a 30-Day Sales Forecast
10. Visualizing Actual vs. Predicted Sales

## 🧠 Model Architecture

- Model: LSTM (Long Short-Term Memory)
- Input Size: 1
- Hidden Size: 64
- Number of Layers: 2
- Dropout: 0.2
- Lookback Window: 30 days
- Training Epochs: 30
- Optimizer: Adam
- Loss Function: Mean Squared Error (MSE)

## 📊 Model Evaluation

The model was evaluated using the following metrics:

| Metric | Result |
|--------|--------|
| MAE | 66,483.30 |
| RMSE | 79,748.70 |

## 🛠️ Technologies Used

- Python
- PyTorch
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Google Colab

## 📈 Results

The trained LSTM model was used to predict sales based on historical patterns.

The project includes visualizations comparing actual and predicted sales, as well as a forecast of the next 30 days.

## 🚀 Future Improvements

- Include additional features such as promotions and holidays.
- Improve prediction accuracy through model optimization.
- Experiment with different forecasting architectures.

## 👩‍💻 Author

Shahad Abu Jabal
