# Forecast.py Code Documentation

## Classes

### Forecast
- Attributes:
  - `current`: An instance of the `Current` class representing the current weather conditions.
  - `hourly`: A list of `Hourly` instances representing hourly weather forecasts.
  - `daily`: A list of `Daily` instances representing daily weather forecasts.

### Current
- Attributes:
  - `standouts`: A list of notifications marking significant weather alerts.
  - `dt`: A `datetime` object representing the date and time of the current weather data.
  - `sunrise`: A string representing the time of sunrise.
  - `sunset`: A string representing the time of sunset.
  - `temp`: The temperature in Fahrenheit.
  - `feels_like`: The perceived temperature in Fahrenheit.
  - `pressure`: The atmospheric pressure.
  - `humidity`: The relative humidity.
  - `dew_point`: The dew point temperature in Fahrenheit.
  - `uvi`: The UV index.
  - `clouds`: The cloudiness percentage.
  - `visibility`: The visibility distance in meters.
  - `wind_speed`: The wind speed in miles per hour.
  - `wind_deg`: The wind direction in degrees.
  - `weather`: A list of `Weather` instances representing the weather conditions.

### Hourly
- Attributes:
  - `dt`: A `datetime` object representing the date and time of the hourly weather data.
  - `temp`: The temperature in Fahrenheit.
  - `feels_like`: The perceived temperature in Fahrenheit.
  - `pressure`: The atmospheric pressure.
  - `humidity`: The relative humidity.
  - `dew_point`: The dew point temperature in Fahrenheit.
  - `uvi`: The UV index.
  - `clouds`: The cloudiness percentage.
  - `visibility`: The visibility distance in meters.
  - `wind_speed`: The wind speed in miles per hour.
  - `wind_deg`: The wind direction in degrees.
  - `wind_gust`: The wind gust speed in miles per hour.
  - `weather`: A list of `Weather` instances representing the weather conditions.
  - `pop`: The probability of precipitation.

### Daily
- Attributes:
  - `dt`: A `datetime` object representing the date and time of the daily weather data.
  - `sunrise`: A string representing the time of sunrise.
  - `sunset`: A string representing the time of sunset.
  - `moonrise`: A string representing the time of moonrise.
  - `moonset`: A string representing the time of moonset.
  - `moon_phase`: The moon phase.
  - `summary`: A summary of the weather conditions.
  - `temp`: A dictionary with temperature values for different times of the day.
  - `feels_like`: A dictionary with perceived temperature values for different times of the day.
  - `pressure`: The atmospheric pressure.
  - `humidity`: The relative humidity.
  - `dew_point`: The dew point temperature in Fahrenheit.
  - `wind_speed`: The wind speed in miles per hour.
  - `wind_deg`: The wind direction in degrees.
  - `wind_gust`: The wind gust speed in miles per hour.
  - `weather`: A list of `Weather` instances representing the weather conditions.
  - `clouds`: The cloudiness percentage.
  - `pop`: The probability of precipitation.
  - `rain`: The amount of rainfall (if applicable).
  - `snow`: The amount of snowfall (if applicable).
  - `uvi`: The UV index.

### Weather
- Attributes:
  - `id`: The weather condition ID.
  - `main`: The main weather condition.
  - `description`: A description of the weather condition.
  - `icon`: The weather condition icon.

## Functions

### get_forecast(zipcode)
Gets the full forecast at the specified zip code and returns it as a `Forecast` object. This function makes an API call to OpenWeather.

- Parameters:
  - `zipcode`: The zipcode of the location for the forecast.

- Returns:
  - `forecast`: A `Forecast` object containing the results of the API call.

## Usage Example

```python
# Import required modules
from datetime import datetime
import requests
import pgeocode
import credentials

# Classes and functions...

nomi = pgeocode.Nominatim('us')
query = nomi.query_postal_code("11360")

data = {
    "lat": query["latitude"],
    "lon": query["longitude"]
}

api_key = credentials.api_key

# Example usage
forecast = get_forecast("11360")
print(forecast.current)
print(forecast.hourly[0])
print(forecast.daily[0])
