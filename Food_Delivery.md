## Delivery Time Prediction System

This project is an end-to-end machine learning application designed to predict food delivery times based on real-world operational factors such as traffic, weather conditions, courier characteristics, and preparation time.

The system combines feature engineering, model training, and an interactive user interface deployed via Hugging Face Spaces.

## 📌 Overview

Accurate delivery time estimation is critical for logistics and customer satisfaction. This project focuses on building a predictive model that captures both environmental and operational dynamics of delivery systems.

A key contribution of this work is the introduction of a derived feature (prep_time), representing the time between order placement and pickup, which significantly improves model performance.

⚙️ Features
* 📊 Data preprocessing and cleaning pipeline
* 🧠 Machine learning model (Random Forest Regressor)
* 🔧 Feature engineering (distance, prep time, traffic, etc.)
* 🔍 Feature importance analysis and correlation insights
* 🌐 Interactive prediction interface (Gradio + Hugging Face)
* 📦 Ready-to-deploy structure


## 🧮 Model Details
* Algorithm: Random Forest Regressor
* Target Variable: Time_taken(min)
* Evaluation Metric: Mean Absolute Error (MAE)
* Key Features Used:
* Delivery_person_Age
* Delivery_person_Ratings
* distance
* Vehicle_condition
* multiple_deliveries
* Road_traffic_density
* Weatherconditions
* prep_time (engineered feature)
* is_weekend

## 🧪 Feature Engineering

One of the most impactful improvements comes from:
prep_time = Time_Order_picked - Time_Orderd

This feature captures:

* restaurant preparation delays
* operational inefficiencies
* peak-hour effects

Additionally:

categorical variables are encoded using one-hot encoding
invalid or noisy values are filtered
datetime features are transformed into meaningful signals

## 📈 Analysis & Insights

The project includes:

* Correlation matrix visualization
* Feature importance ranking
* Scatter plots for key relationships

### Findings show that:
> distance and prep_time are the most influential variables
> traffic density significantly affects delivery duration
> raw timestamps are less useful than engineered time difference

<img width="920" height="679" alt="image" src="https://github.com/user-attachments/assets/f8446826-8d02-483a-8bb7-58ced3a06064" />
<img width="1653" height="825" alt="image" src="https://github.com/user-attachments/assets/26b05cfc-5c94-494a-a340-c1433c49ffeb" />
