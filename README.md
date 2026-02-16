# Deployed ML Classifier: Asteroid Hazard Prediction

An end-to-end Machine Learning application that classifies asteroids as hazardous or non-hazardous based on NASA Jet Propulsion Laboratory (JPL) data. This project features a trained **Random Forest** model deployed via a **Streamlit** web interface for real-time inference.

## 📌 Project Overview
The goal of this project is to provide an accessible interface for predicting the potential threat level of Near-Earth Objects (NEOs). By inputting astronomical parameters such as diameter and velocity, the application utilizes a serialized machine learning model to categorize the asteroid's hazard status.

## 🛠 Tech Stack
* **Modeling:** Scikit-learn (Random Forest Classifier)
* **Deployment:** Streamlit
* **Serialization:** Pickle
* **Data Handling:** Pandas, NumPy

## 🧠 Machine Learning Workflow

### 1. Model Development
* **Algorithm:** Random Forest Classifier was chosen for its robustness and high performance on tabular astronomical data.
* **Features:** The model evaluates key metrics such as Absolute Magnitude, Estimated Diameters, Relative Velocity, and Miss Distance.
* **Serialization:** The trained model is stored in `RandomForest_Pickle_File_Asteroid.pkl` to enable fast, "cold-start" loading within the app.

### 2. Streamlit Application Logic
* **Interactive Input:** Users can input asteroid metrics via an intuitive sidebar/slider interface.
* **Prediction Engine:** The backend processes inputs through the pre-loaded Random Forest model to generate instantaneous results.
* **User Feedback:** Clear visual indicators for "Hazardous" vs. "Non-Hazardous" status.

## 📊 Methodology
* **Preprocessing:** Data normalization and feature engineering were performed to ensure model accuracy across varying scales of orbital data.
* **Integration:** The logic ensures that user-entered data is correctly formatted to match the model's training feature vector.
* **Deployment Readiness:** The repository is structured for seamless hosting on Streamlit Cloud or similar PaaS providers.

---
*Developed by [Chinmay Kulkarni](https://github.com/ckulkarni13)*
