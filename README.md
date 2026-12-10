<p align="center"><img src="https://raw.githubusercontent.com/biswal-prem-5677/weather-realtime/main/assets/banner.svg" alt="weather-realtime" width="100%"/></p>

<div align="center">

# 🌦️ weather-realtime

**A tiny, dependable weather logger that builds its own dataset, automatically, every 15 minutes.**

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-Scheduled-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![OpenWeatherMap](https://img.shields.io/badge/Data-OpenWeatherMap-EB6E4B?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</div>

---

## Overview

`weather-realtime` fetches current weather for a city from the [OpenWeatherMap Current Weather API](https://openweathermap.org/current) and appends one observation to `weather_realtime.csv`. A scheduled GitHub Actions workflow runs the collector every 15 minutes and commits the updated CSV, so the repository grows into a real-time, version-controlled weather dataset with no server to maintain.

> **No data is invented.** Every value in the CSV comes directly from the API response.

## How it works

```text
GitHub Actions (cron: every 15 min)
        │
        ▼
weather_collector.py ──► OpenWeatherMap API
        │
        ▼
weather_realtime.csv  (append one row, skip duplicates)
        │
        ▼
Workflow commits the CSV back to the repository
```

## Dataset schema

| Column | Description |
| :-- | :-- |
| `Timestamp` | Local collection time (`YYYY-MM-DD HH:MM:SS`) |
| `City` | City name as returned by the API |
| `Latitude`, `Longitude` | Coordinates of the location |
| `Temperature_C` | Temperature in °C |
| `Feels_Like_C` | Perceived temperature in °C |
| `Humidity_Percent` | Relative humidity |
| `Pressure_hPa` | Atmospheric pressure |
| `Wind_Speed_mps` | Wind speed in metres per second |
| `Cloud_Cover_Percent` | Cloudiness |
| `Weather_Condition` | Main condition group (e.g. `Clouds`, `Rain`) |
| `Weather_Description` | Human-readable description |
| `Visibility_m` | Visibility in metres (when reported) |

Duplicate observations (same `City` and `Timestamp`) are skipped automatically.

## Run it locally

```bash
git clone https://github.com/biswal-prem-5677/weather-realtime.git
cd weather-realtime
pip install -r requirements.txt

export OPENWEATHER_API_KEY="your_api_key"      # Windows PowerShell: $env:OPENWEATHER_API_KEY="your_api_key"
python weather_collector.py "Bhubaneswar"
```

Each run appends one row to `weather_realtime.csv`.

## Automate it on your own fork

1. Get a free API key from [OpenWeatherMap](https://openweathermap.org/api).
2. In your repository go to **Settings → Secrets and variables → Actions**.
3. Add a **secret** named `OPENWEATHER_API_KEY`.
4. Add a **variable** named `WEATHER_LOCATION` with the city to track.
5. Enable Actions. The **Weather Update** workflow runs every 15 minutes, and you can also trigger it manually from the *Actions* tab with an optional location override.

> GitHub may delay scheduled workflows during periods of high load, so timestamps are not guaranteed to be exactly 15 minutes apart.

## Project structure

```text
weather-realtime/
├── .github/workflows/weather_update.yml   # Scheduled collection + commit
├── weather_collector.py                   # API call, CSV append, dedupe
├── weather_realtime.csv                   # The growing dataset
└── requirements.txt
```

## Ideas for extension

- Track several cities in one run
- Add plots or a small dashboard from the CSV
- Add alerts for extreme conditions

## Author

Built by **[Priyabrata Biswal](https://github.com/biswal-prem-5677)**.
