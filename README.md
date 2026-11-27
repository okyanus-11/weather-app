# Weather App

A lightweight Python command-line weather app that retrieves current conditions from the [OpenWeatherMap API](https://openweathermap.org/api).

<p>
  <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.10+">
  <img src="https://img.shields.io/badge/Interface-CLI-444444?style=flat-square" alt="Command line interface">
  <img src="https://img.shields.io/badge/API-OpenWeatherMap-orange?style=flat-square" alt="OpenWeatherMap API">
</p>

## Features

- Look up current weather by city.
- Choose metric or imperial units.
- Enter a city interactively when no argument is supplied.
- Keep API credentials in a local `.env` file.

## Requirements

- Python 3.10+
- An OpenWeatherMap API key

## Quick start

**Windows PowerShell**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

**Linux / macOS**

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
```

Add your key to `.env`:

```env
WEATHER_API_KEY=your_api_key_here
```

Do not commit your real API key.

## Usage

```bash
python weather_app.py Istanbul
python weather_app.py "New York" --units imperial
python weather_app.py
```

Run `python weather_app.py --help` to see the available options.

## Project structure

```text
weather-app/
├── tests/
├── .env.example
├── .gitignore
├── requirements.txt
└── weather_app.py
```

## License

See [LICENSE](LICENSE).
