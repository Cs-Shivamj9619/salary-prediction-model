# Salary Prediction Web App

An interactive Streamlit web application that predicts salaries from 5 demographic and career features using a pre-trained regression model (`salary_prediction_model (2).pkl`) and saved categorical encoders (`label_encoder (1).pkl`).

## Repository Structure
- `salary_prediction_deployment.py` — Streamlit web app that collects user inputs, encodes categorical fields with the saved `LabelEncoder` dictionary, and displays the predicted salary.
- `salary_prediction_model (2).pkl` — Serialized pre-trained regression model (1.65 MB).
- `label_encoder (1).pkl` — Saved `LabelEncoder` dictionary for categorical features (5.1 KB).
- `requirements.txt` — Python dependencies.

## Input Features
The app accepts 5 inputs:
- **Age** — Numeric (`18–60`)
- **Gender** — Dropdown (from saved encoder classes)
- **Education Level** — Dropdown (from saved encoder classes)
- **Job Title** — Dropdown (from saved encoder classes)
- **Years of Experience** — Numeric (`0–40`)

## How to Run

1. Clone the repository:

        git clone https://github.com/Cs-Shivamj9619/salary-prediction-model.git
        cd salary-prediction-model

2. Install dependencies:

        pip install -r requirements.txt

3. Launch the Streamlit app:

        streamlit run salary_prediction_deployment.py

## Tech Stack
Python • Streamlit • scikit-learn (`1.6.1`) • XGBoost • pandas • NumPy • joblib
