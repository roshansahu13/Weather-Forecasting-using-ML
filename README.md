Project Overview

This project is a Python-based Weather Application that fetches real-time weather data using the OpenWeatherMap API and predicts whether the temperature feels Cold or Warm using a K-Nearest Neighbors (KNN) machine learning model.
The application features a Graphical User Interface (GUI) built with Tkinter, making it user-friendly and interactive.

🚀 Features

🌍 Fetches real-time weather data for any city

📊 Displays:

Current temperature

Minimum & maximum temperature

Pressure

Humidity

Wind speed

Sunrise & sunset time

🤖 Uses Machine Learning (KNN) to classify temperature as Cold or Warm

🖥️ Simple and clean Tkinter GUI

⌨️ Press Enter to get weather details instantly

🧠 Machine Learning Model

Algorithm Used: K-Nearest Neighbors (KNN)

Features:

Temperature (°C)

Humidity (%)

Labels:

0 → Cold
Technologies & Libraries Used

Python

Tkinter – GUI development

Requests – API calls

NumPy – Data handling

Scikit-learn – Machine learning (KNN)

Time – Time formatting

🌐 API Used

OpenWeatherMap API

Provides real-time weather information

Temperature, humidity, wind, pressure, sunrise & sunset data

🔑 Make sure to replace the API key with your own for production use.

⚙️ How the Application Works

User enters a city name in the input field

App sends a request to the OpenWeatherMap API

Weather data is extracted and converted to Celsius

Temperature & humidity are passed to the KNN model

Model predicts whether the weather is Cold or Warm

All results are displayed in the GUI
Future Improvements

Use a larger real-world dataset for better predictions

Add more weather categories (Hot, Moderate, Cold)

Improve GUI design

Add error handling for invalid city names

Deploy as a desktop executable or web app

1 → Warm

The model is trained on a sample dataset to demonstrate basic weather classification logic.
