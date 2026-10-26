# ❤️ Heart Disease Prediction Using Machine Learning

## 📌 Project Overview

This project is a Machine Learning-based Heart Disease Prediction Web Application built using Python and Streamlit. It predicts the risk of heart disease based on user-provided health parameters using a trained Logistic Regression model.

The application provides a simple and interactive interface where users can enter their health details and receive a model-generated prediction.

## 🎯 Objectives

- Predict the risk of heart disease using a trained Machine Learning model.
- Build an interactive web application using Streamlit.
- Apply feature scaling to prepare input data for prediction.
- Process categorical and numerical features consistently with the trained model.

## 🛠️ Technologies Used

- Python – Programming language
- Pandas – Data manipulation and preprocessing
- Scikit-learn – Machine Learning and feature scaling
- Joblib– Loading saved model and preprocessing files
- Streamlit – Web application interface
- Logistic Regression – Classification algorithm

## 🩺 Input Features

The application collects the following information:

- Age
- Sex
- Chest Pain Type
- Resting Blood Pressure
- Cholesterol Level
- Fasting Blood Sugar
- Resting ECG
- Maximum Heart Rate
- Exercise-Induced Angina
- Oldpeak (ST Depression)
- ST Slope

These features are processed and passed to the trained model to generate a prediction.

## ⚙️ How It Works

1. The user enters health-related information through the Streamlit interface.
2. The application converts the inputs into a Pandas DataFrame.
3. Missing expected feature columns are added with zero values.
4. Features are arranged according to the saved training column order.
5. The saved scaler transforms the input features.
6. The trained Logistic Regression model predicts the output.
7. The application displays the predicted risk category.

## 📂 Project Structure

Heart-Disease-Prediction/
│
├── app.py
├── LogisticRegression_heart.pkl
├── scaler.pkl
├── columns.pkl
├── requirements.txt
├── README.md
└── .gitignore

## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Anshika-Gupta115/Heart-Disease-Prediction.git
cd Heart-Disease-Prediction
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Application

```bash
python -m streamlit run app.py
```
## 🔮 Prediction Output

The application displays one of two model predictions:

- High Risk of Heart Disease
- Low Risk of Heart Disease

The result depends on the input values and the trained model's output.

## 🌟 Key Features

- Interactive and user-friendly interface
- Real-time prediction after submitting inputs
- Support for numerical and categorical health features
- Reusable trained model and preprocessing objects
- Lightweight web application built with Streamlit

## 🔮 Future Improvements

- Improve model performance through evaluation and hyperparameter tuning.
- Display prediction probabilities and relevant evaluation metrics.
- Add visualizations for important health features.
- Improve the interface and user experience.
- Deploy the application online for demonstration purposes.

## ⚠️ Disclaimer

This project is developed for educational and demonstration purposes only. Its predictions are not a medical diagnosis and must not be used to determine an individual's actual heart disease risk or treatment. Consult a qualified healthcare professional for medical evaluation.

## 👩‍💻 About the Author

Anshika Gupta
BCA Final Year Student | Aspiring AI/ML Engineer

Passionate about Artificial Intelligence, Machine Learning, Deep Learning, and Computer Vision, with hands-on experience in developing intelligent, data-driven applications. Focused on building practical AI solutions, exploring advanced deep learning techniques, and continuously strengthening skills in Python, predictive modeling, and real-world problem-solving.

Areas of Interest: Artificial Intelligence | Machine Learning | Deep Learning | Computer Vision | Data Science
