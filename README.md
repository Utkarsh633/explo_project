# Aircraft Engine Remaining Useful Life (RUL) Prediction

## Overview

This project develops a multi-model machine learning pipeline to predict the **Remaining Useful Life (RUL)** of aircraft engines using the **NASA C-MAPSS turbofan engine degradation dataset**.

The project compares both traditional machine learning and deep learning approaches for predictive maintenance by learning degradation patterns from multivariate time-series sensor data.

---

## Problem Statement

Unexpected engine failures can lead to increased maintenance costs and operational downtime. Predicting the Remaining Useful Life (RUL) of an engine enables condition-based maintenance, improving reliability and reducing maintenance expenses.

This project aims to estimate engine RUL using historical sensor measurements collected throughout an engine's operational lifecycle.

---

## Dataset

- **Dataset:** NASA C-MAPSS Turbofan Engine Degradation Simulation Dataset
- Multivariate time-series sensor readings
- Multiple engine operating cycles
- Target variable: Remaining Useful Life (RUL)

> **Note:** The dataset is not included in this repository. Download it from NASA and place the files inside the project directory before running the notebook.

---

## Workflow

1. Data preprocessing
2. Feature selection
3. Data normalization
4. Sequence generation for time-series models
5. Model training
6. Performance evaluation using RMSE
7. Comparative analysis

---

## Models Implemented

- Linear Regression
- LSTM (Long Short-Term Memory)
- GRU (Gated Recurrent Unit)
- CNN-LSTM Hybrid Network

---

## Technologies Used

- Python
- TensorFlow / Keras
- Scikit-learn
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

---

## Evaluation Metric

- Root Mean Squared Error (RMSE)

---

## Repository Structure

```
.
├── RUL_predictor.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Future Improvements

- Hyperparameter optimization
- Transformer-based time-series models
- Explainable AI (SHAP/LIME)
- Model deployment using Streamlit or Flask
- Real-time inference pipeline

---

## Author

Parth Burande,Nikhil Sharma , Manav Kumar Deo , Palash Gaur , Utkarsh Sharma
