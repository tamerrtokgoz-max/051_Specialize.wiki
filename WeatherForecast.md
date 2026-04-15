## Weather Forecasting using Python

In weather forecasting is an application of Time Series Forecasting where we use time-series data and algorithms to make forecasts for a given time. If you want to learn how to forecast the weather using your Data Science skills, this article is for you. In this article, I will take you through the task of weather forecasting using Python.

## Weather Forecasting
Weather forecasting is the task of forecasting weather conditions for a given location and time. With the use of weather data and algorithms, it is possible to predict weather conditions for the next n number of days.

For forecasting weather using Python, we need a dataset containing historical weather data based on a particular location. I found a dataset online
url = "https://api.open-meteo.com/v1/forecast?latitude=37.0&longitude=35.3&current_weather=true"
The location is Adana / Turkiye

In the section below, you will learn how we can analyze and forecast the weather using Python.

## Analyzing Temperature Change
Also analyze the temperature change in Adana over the years. For this task, I will first convert the data type of the date column into datetime. Then I will add two new columns in the dataset for year and month values.

## Forecasting Weather using Python
Now let’s move to the task of weather forecasting. I will be using the Facebook prophet model for this task. The Facebook prophet model is one of the best techniques for time series forecasting.

<img width="707" height="461" alt="image" src="https://github.com/user-attachments/assets/ae6356bf-0be7-4bae-9a1d-3fa56fa67919" />

<img width="698" height="234" alt="image" src="https://github.com/user-attachments/assets/d334c6e8-a35d-4040-a3b9-33ffe65cedca" />

<img width="1830" height="754" alt="image" src="https://github.com/user-attachments/assets/9f222cc7-2d10-4f8b-b61e-113d5b847602" />


