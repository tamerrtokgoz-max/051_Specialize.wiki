## Earthquake Prediction and Risk Analysis System

This project aims to analyze earthquake data using machine learning techniques and generate predictive insights based on historical seismic activity.

The workflow includes:

* Real-time data collection from the USGS API
* Data preprocessing and feature engineering
* Spatial clustering of earthquake regions
* Predictive modeling using Random Forest
* Performance evaluation using regression metrics
* Visualization of predictions and risk distribution

The goal is to build an intelligent system that can:

* Identify patterns in earthquake occurrences
* Estimate potential future magnitudes
* Highlight high-risk geographic zones

📊 2. DATA COLLECTION EXPLANATION

The dataset is obtained from the United States Geological Survey API, which provides real-time global earthquake records.

Each record includes:

* Magnitude
* Time of occurrence
* Geographic coordinates (latitude & longitude)
* Depth

This ensures the model is trained on live and continuously updated data.

## 🧠 3. FEATURE ENGINEERING 

Feature engineering is critical in time-series based earthquake prediction.

We introduce:
Lag Features (lag1, lag2)
→ Capture temporal dependency of previous earthquakes
Rolling Mean
→ Smooths short-term fluctuations and highlights trends
Clustering Feature
→ Groups earthquakes into spatial regions using K-Means
These features help the model understand both:

Temporal patterns
Spatial distributions

## 📍 4. CLUSTERING AÇIKLAMA

We apply K-Means clustering to group earthquakes into geographic zones.
This allows the model to:
* Detect regional seismic patterns
* Differentiate between high-risk and low-risk zones
* Improve prediction accuracy by adding spatial awareness

## 🤖 5. MODEL EXPLANATION

We use a Random Forest Regressor model.

Why Random Forest?

Handles non-linear relationships well
Robust to noise in earthquake data
Works effectively with mixed feature types


## 📊 7. GRAPH

This plot compares:
Actual earthquake magnitudes
Predicted values from the model
A well-performing model should show:
Close alignment between the two curves
Minimal deviation over time,

## 🌍 8. HEATMAP

The heatmap visualizes earthquake density geographically.

It helps to:
Identify high-risk regions
Detect seismic clusters
Support risk assessment and planning

🧾 9. FINAL CONCLUSION

This project demonstrates how machine learning can be applied to real-world geophysical data.

Key outcomes:
Successfully modeled earthquake magnitude patterns
Incorporated both spatial and temporal features
Built a scalable and real-time data pipeline

## Future improvements may include:

Deep learning models (LSTM) for time-series prediction
Integration with early warning systems
Real-time risk scoring dashboards
"Developed an end-to-end earthquake prediction system using real-time USGS data, incorporating clustering, feature engineering, and Random Forest regression, achieving strong predictive performance (R² > 0.8)."

<img width="1190" height="626" alt="image" src="https://github.com/user-attachments/assets/d2f177aa-ad4c-4599-bfe5-11aebfeffd7f" />

<img width="1044" height="510" alt="image" src="https://github.com/user-attachments/assets/92823a9b-76a2-4917-ada3-32b396295c55" />

<img width="1648" height="810" alt="image" src="https://github.com/user-attachments/assets/5d1234b0-0b55-4ef4-81f1-7f5caf171c6c" />

