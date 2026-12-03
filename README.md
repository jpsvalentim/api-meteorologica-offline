# Offline Weather API

![Python](https://img.shields.io/badge/Python-3.10+-3776AB)
![FastAPI](https://img.shields.io/badge/Framework-FastAPI-009688)
![API](https://img.shields.io/badge/API-REST-blue)
![Data](https://img.shields.io/badge/Data-JSON-orange)

## Overview

A lightweight REST API developed with Python and FastAPI 
to provide simulated meteorological data from a local 
JSON dataset.

The project was designed as an educational resource for 
practical assessments involving HTTP requests, REST API 
consumption, JSON processing, and software integration.

The API operates independently of external weather services, 
providing a controlled environment for educational activities.

## Features

- RESTful HTTP endpoints.
- Current and hourly weather data.
- Query parameter filtering.
- Request parameter validation.
- HTTP error handling.
- Local JSON data source.
- Interactive API documentation with Swagger UI.

## Technology Stack

- Python 3.10+
- FastAPI
- Uvicorn
- JSON

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | API information |
| GET | `/health` | Health check |
| GET | `/v1/forecast` | Weather data retrieval |

## Getting Started

Clone the repository:

```bash
git clone https://github.com/jpsvalentim/offline-weather-api.git
cd offline-weather-api
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment and install dependencies:

```bash
pip install -r requirements.txt
```

Start the application:

```bash
uvicorn app.main:app --reload
```

## API Documentation

- Base URL: http://127.0.0.1:8000
- Swagger UI: http://127.0.0.1:8000/docs

## Data Source

Weather data is simulated and stored locally in JSON format, 
representing Jaraguá do Sul, Santa Catarina, Brazil.

The response structure is inspired by the Open-Meteo API, 
without implementing its complete specification.

## Author

Developed by João Pedro Silva Valentim.

[GitHub](https://github.com/jpsvalentim)
