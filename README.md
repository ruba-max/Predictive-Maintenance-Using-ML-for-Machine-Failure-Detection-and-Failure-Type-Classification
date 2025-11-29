# Predictive Maintenance Using ML for Machine Failure Detection and Failure Type Classification
## 📌 Project Overview

###### This project focuses on developing a Predictive Maintenance system using Machine Learning to identify whether a machine will fail (binary classification) and classify the type of failure (multiclass classification).
Using the AI4I 2020 Predictive Maintenance Dataset, the project analyzes industrial sensor readings—such as air temperature, process temperature, rotational speed, torque, and tool wear—to detect machine failure patterns and classify failure modes including TWF, HDF, PWF, OSF, and RNF.

#### The workflow includes:
###### Sensor data exploration
###### Outlier detection
###### Feature engineering
###### Binary & multiclass ML modeling
###### Model evaluation
###### Feature importance analysis using ELI5
###### Real-world prediction on new samples

###### This project demonstrates a complete end-to-end predictive maintenance pipeline suitable for real industrial applications.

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

###### Name: AI4I 2020 Predictive Maintenance Dataset
###### Source: UCI Machine Learning Repository
###### Features Include:
###### Air temperature [K]	Machine air temperature
###### Process temperature [K]	Internal process temp
###### Rotational speed [rpm]	Machine RPM
###### Torque [Nm]	Current torque level
###### Tool wear [min]	Tool usage time
###### Machine failure	Binary failure indicator
###### TWF / HDF / PWF / OSF / RNF	Failure mode indicators
###### Type (L/M/H)	Product quality type

###### Total Samples: 10,000
###### Total Features: 14

## ⚙️ Methodology

#### 1️⃣ Data Loading & Preprocessing
###### Loaded CSV sensor data
###### Checked missing values
###### Converted categorical “Type” to numeric
###### Created new column Failure_type using failure mode flags
#### 2️⃣ Exploratory Data Analysis (EDA)
###### Class distribution visualization
###### Scatter plots between temperatures
###### Relationship between failure types
###### Boxplots for outlier detection in RPM, Torque, and Tool Wear
#### 3️⃣ Feature Engineering
###### Inputs used for modeling:
###### Air temperature [K]
###### Process temperature [K]
###### Rotational speed [rpm]
###### Torque [Nm]
###### Tool wear [min]
#### 4️⃣ Model Development
###### Built two ML models:
###### Random Forest Classifier
###### Logistic Regression
###### Performed:
###### Train-test split
###### Model training
###### Accuracy evaluation
###### Confusion matrix visualization
#### 5️⃣ Model Interpretation with ELI5
###### Feature importance scores
###### Permutation importance
###### Explanation of single predictions
###### Helps understand why the model predicted failure
#### 6️⃣ Failure Type Classification
###### Switched target to Failure_type (multiclass) and trained both models again.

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
