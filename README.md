# Heart Disease Risk Prediction

A simple Streamlit web application that predicts a user's risk of heart disease based on key health indicators, using a K-Nearest Neighbors (KNN) machine learning model.

## Project Description

This app takes basic patient health information as input — such as age, sex, chest pain type, blood pressure, cholesterol, and other clinical measurements — and uses a pre-trained KNN classification model to predict whether the person is at **High Risk** or **Low Risk** of heart disease. The app is built with Streamlit for an interactive and easy-to-use web interface.

## Technologies Used

- Python
- Streamlit
- Pandas
- Joblib
- Scikit-learn (KNN model + scaler)

## How the Streamlit App Works

1. The app loads a pre-trained KNN model (`KNN_heart.pkl`), a fitted scaler (`scaler.pkl`), and the expected input columns (`columns.pkl`).
2. The user provides their health details through interactive sliders and dropdowns:
   - Age
   - Sex
   - Chest Pain Type
   - Resting Blood Pressure
   - Cholesterol
   - Fasting Blood Sugar
   - Resting ECG
   - Max Heart Rate
   - Exercise-Induced Angina
   - Oldpeak (ST Depression)
   - ST Slope
3. When the **Predict** button is clicked, the app:
   - Converts the inputs into a properly formatted dataframe matching the model's expected columns
   - Fills in any missing one-hot encoded columns with 0
   - Scales the input using the saved scaler
   - Runs the scaled input through the KNN model to generate a prediction
4. The result is displayed on screen:
   - ⚠️ High Risk of Heart Disease
   - ✅ Low Risk of Heart Disease

## Project Files

```
Heart-Disease-Prediction/
│
├── app.py              # Main Streamlit application
├── heart.csv            # Dataset used for training the model
├── KNN_heart.pkl         # Pre-trained KNN classification model
├── scaler.pkl            # Fitted scaler for input preprocessing
├── columns.pkl            # Expected input columns for the model
├── requirements.txt        # Python dependencies
├── README.md              # Project documentation
└── .gitignore              # Files/folders excluded from Git tracking
```

## Installation Instructions

1. Clone this repository:
   ```
   git clone https://github.com/<your-username>/Heart-Disease-Prediction.git
   cd Heart-Disease-Prediction
   ```

2. (Optional but recommended) Create and activate a virtual environment:
   ```
   python -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```

3. Install the required dependencies:
   ```
   pip install -r requirements.txt
   ```

## How to Run the Streamlit App

Make sure `app.py`, `KNN_heart.pkl`, `scaler.pkl`, and `columns.pkl` are in the same folder, then run:

```
streamlit run app.py
```

The app will open in your default web browser.

## Author

**Farhan Khizar**

## Medical Disclaimer

This application is intended for educational and informational purposes only. It is **not** a medical diagnostic tool and should **not** be used as a substitute for professional medical advice, diagnosis, or treatment. Always consult a qualified healthcare provider regarding any health concerns.
