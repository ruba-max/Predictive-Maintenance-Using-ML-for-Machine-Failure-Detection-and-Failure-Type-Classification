# Predictive Maintenance Using ML for Machine Failure Detection and Failure Type Classification

This project focuses on developing a Predictive Maintenance system using Machine Learning to identify whether a machine will fail and classify the type of failure. Using the AI4I 2020 Predictive Maintenance Dataset, the project analyzes industrial sensor readings—such as air temperature, process temperature, rotational speed, torque, and tool wear—to detect machine failure patterns and classify failure modes, including TWF, HDF, PWF, OSF, and RNF.

## The workflow includes:

1. Sensor data exploration
2. Outlier detection
3. Feature engineering
4. Binary & multiclass ML modeling
5. Model evaluation
6. Feature importance analysis using ELI5
7. Real-world prediction on new samples

This project demonstrates a complete end-to-end predictive maintenance pipeline suitable for real industrial applications.

## 🎯 Objectives
#### Binary Classification
###### Predict whether Machine Failure = 1 or 0 based on sensor features.
#### Multiclass Classification
###### Classify failure type among:
###### TWF – Tool Wear Failure
###### HDF – Heat Dissipation Failure
###### PWF – Power Failure
###### OSF – Overstrain Failure
###### RNF – Random Failure
#### Additional Goals
###### Perform sensor-based EDA and visualize failure distribution
###### Detect outliers using boxplots
###### Build ML models (Random Forest & Logistic Regression)
###### Evaluate model accuracy, precision, recall, and confusion matrix
###### Use ELI5 to interpret feature importance
###### Build predictive system for new sensor inputs

## 📁 Dataset

Name: AI4I 2020 Predictive Maintenance Dataset

Source: UCI Machine Learning Repository

## ⚙️ Methodology

1. Data Loading & Preprocessing
2. Exploratory Data Analysis (EDA)
3. Feature Engineering
4. Model Development
5. Failure Type Classification


## 🚀 Results & Insights

###### | Task(Random Forest)           | Accuracy   
###### | ----------------------------- | --------
###### | **Binary Classification**     | 98.6% 
###### | **Multiclass Classification** | 98.44% 

###### | Task(Logistic Regression)     | Accuracy   
###### | ----------------------------- | --------
###### | **Binary Classification**     | 97.4% 
###### | **Multiclass Classification** | 97%
###### Failure Type Prediction
#### ✔️ Key Sensor Influences
###### Top contributing features (via ELI5):
###### Rotational speed (RPM)
###### Torque
###### Tool wear
###### These factors strongly influence machine degradation.
#### ✔️ Model Reliability
###### The results show stable generalization with no major overfitting, indicating the models are suitable for predictive maintenance tasks.

## 🛠 Tech Stack
###### Python
###### Pandas – Data loading & manipulation
###### NumPy – Numerical operations
###### Matplotlib / Seaborn – EDA & visualizations
###### Scikit-learn – ML model building
###### ELI5 – Model interpretation & explainability
