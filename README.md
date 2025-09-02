# 🩺 Diabetes Prediction using Machine Learning

This project is a machine learning model that predicts whether a person is likely to have diabetes based on certain health parameters. It uses the PIMA Indian Diabetes Dataset and applies data preprocessing, feature scaling, and classification algorithms to make predictions.

📊 Dataset

The dataset contains medical details of patients, including:

Pregnancies

Glucose Level

Blood Pressure

Skin Thickness

Insulin

BMI (Body Mass Index)

Diabetes Pedigree Function

Age

Each record is labeled as 1 (Diabetic) or 0 (Non-Diabetic).

⚙️ Project Workflow

Data Preprocessing – Handling missing values, standardizing features.

Exploratory Data Analysis (EDA) – Understanding data patterns and correlations.

Model Building – Training machine learning model using SVM (Support Vector Machine)

Model Evaluation – Checking accuracy

Deployment Script – A Python script (main.ipynb) that allows users to input health details and get a diabetes prediction.

🚀 Features

User can enter medical details manually to test predictions.

Uses scikit-learn for preprocessing and model training.

Trained model can be reused for deployment (e.g., in Flask/Streamlit apps).

🛠️ Technologies Used

Python (NumPy, Pandas, Matplotlib, Seaborn)

Scikit-learn

Jupyter Notebook
