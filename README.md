# Weather Forecast Application

A desktop-based weather application developed using Python and PyQt5 that retrieves real-time weather information for user-entered cities using the OpenWeatherMap API.

## Features

- Retrieve real-time weather information by city name.
- Display temperature in Celsius.
- Display weather conditions and descriptions.
- Handle HTTP errors and network connectivity issues.
- User-friendly graphical interface.

## Technologies Used

- Python
- PyQt5
- Requests
- OpenWeatherMap REST API
- JSON

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/byreddydinesh6/weather-forecast-app.git
   ```

2. Navigate to the project directory:

   ```bash
   cd weather-forecast-app
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Set your OpenWeatherMap API key as an environment variable.

   **Windows PowerShell:**

   ```powershell
   $env:OPENWEATHER_API_KEY="your_api_key"
   ```

5. Run the application:

   ```bash
   python weather.py
   ```

## API

Weather data is retrieved using the OpenWeatherMap Current Weather API.

## Author

Dinesh

