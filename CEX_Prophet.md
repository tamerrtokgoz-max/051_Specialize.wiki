## Project Description: Currency Forecasting Dashboard
**Overview**
> This project is an interactive web application designed to forecast currency exchange rates using the Prophet forecasting model developed by Meta. The application fetches real-time financial data via the Yahoo Finance API and provides users with visual insights into future price trends, seasonality, and historical patterns.

## Key Features

* Multi-Currency Support: Users can select various currency pairs, including INR/USD, USD/TRY, and EUR/USD.
* Automated Forecasting: Utilizes the Prophet model to handle non-linear trends and daily/weekly/yearly seasonality.
* Interactive Controls: A Streamlit-based interface allows users to adjust the forecast horizon (from 7 to 90 days) dynamically.
* Component Breakdown: Decomposes the exchange rate into trend, weekly, and yearly components for deeper economic analysis.

## Technical Stack
* Language: Python
* Libraries: Prophet (Forecasting), Streamlit (Web Framework), yfinance (Data Source), Pandas & Matplotlib (Data Processing & Visualization).
* Model Logic: The model is trained on 2 years of historical data to ensure it captures both long-term trends and short-term fluctuations.

<img width="1156" height="458" alt="image" src="https://github.com/user-attachments/assets/cfcb2131-7f62-4d2f-89a2-b031055f4bc2" />

<img width="886" height="678" alt="image" src="https://github.com/user-attachments/assets/846f83d4-0be9-46cc-aaa4-22380d74fa22" />

<img width="877" height="821" alt="image" src="https://github.com/user-attachments/assets/65868347-ff8b-4b9d-a834-e3907e251237" />

