## ⚽ Premier League Match & Discipline Predictor
A comprehensive Machine Learning solution designed to forecast match outcomes and disciplinary intensity for the English Premier League (2018-19 Season). This project leverages advanced feature engineering and ensemble learning to provide data-driven insights into football dynamics.

## 🚀 Project Overview
This application serves a dual purpose:
Match Result Prediction: Classifying outcomes into Home Win, Draw, or Away Win using team-specific performance metrics.
Discipline Forecasting: Predicting the total number of cards (yellow/red) in a match based on team aggression and referee tendencies.

## 🛠️ Technical Architecture
Data Integration: Successfully merged multi-source CSV files (Matches, Teams, and League stats) to create a unified training feature set.
Feature Engineering: * Synthesized 'Shots on Target Average' and 'Corner Averages' from raw seasonal data.
Integrated Expected Goals (xG) and Points Per Game (PPG) as high-signal predictors.
Machine Learning Pipeline: * Classification: Utilized a Random Forest Classifier to handle non-linear relationships in match results.
Regression: Implemented a Random Forest Regressor to estimate match volatility (card counts).
Persistence: Models and team databases are serialized using joblib for high-performance inference in production.

## 📊 Key Insights & Visualizations
The project includes deep-dive analytics such as:
Feature Importance: Identifying that xG and PPG are the strongest predictors of victory.
Correlation Analysis: Exploring the link between ball possession and defensive discipline.
Outcome Distribution: Statistical breakdown of home-field advantage across the 380-match season.

## 💻 Tech Stack
Language: Python
Libraries: Pandas, Scikit-Learn, NumPy, Joblib
Visualization: Matplotlib, Seaborn
Deployment: Streamlit (Hugging Face Spaces)

<img width="1360" height="558" alt="image" src="https://github.com/user-attachments/assets/b4493330-996a-486d-bb17-bfa0d8c0c22b" />


<img width="1002" height="833" alt="image" src="https://github.com/user-attachments/assets/55948a1e-8ffc-402b-992f-db0827e074ff" />
