# 💳 Credit Card Fraud Detection Dashboard

This Streamlit app allows you to upload credit card transaction data and detect fraudulent transactions using a trained Random Forest model.

## 🚀 Features
- Upload CSV data with `Time`, `Amount`, and `V1–V28` features
- Predict fraud using a pre-trained model (`RandomForest`)
- Show fraud prediction results with probability scores
- Display fraud distribution using a pie chart

## 📁 Folder Structure
credit-card-fraud-detection/
│
├── streamlit_app.py # Streamlit dashboard code
├── model_rf.pkl # Trained Random Forest model
├── scaler.pkl # Fitted scaler for Amount & Time
├── creditcard_sample.csv # Sample input data (optional)
├── requirements.txt # Python dependencies
└── README.md # This file

## 🛠️ How to Run Locally

1. Clone the repository or download the files.
2. Install dependencies:

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
📊 Dataset
Use the Kaggle Credit Card Fraud Detection Dataset to retrain your model or prepare new samples.
🧠 Model Used
Random Forest trained on the full Kaggle dataset using all principal components (V1–V28), Amount, and Time.

Created with ❤️ for learning and demo purposes.
