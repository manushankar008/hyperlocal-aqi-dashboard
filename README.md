# Hyperlocal Air Quality Prediction & Decision Support System

A project exploring a location-aware air-quality dashboard that combines pollutant data, machine-learning predictions, and understandable risk information to help users interpret local air conditions.

## Project goal

Air-quality readings are difficult to interpret without context. This project aims to present current and predicted air-quality information alongside explanations and practical guidance for users who may be more sensitive to pollution.

## Intended capabilities

- City/location-based air-quality lookup
- Pollutant-level information
- Machine-learning-based AQI prediction
- Risk categories and explanatory guidance
- A web interface for presenting results

The exact functionality available depends on the current frontend and backend implementation. This repository should be treated as a development project rather than a certified environmental-monitoring or health-advisory service.

## Technology

The repository contains a Python backend and a separate frontend application. The backend includes model-training and prediction scripts; the frontend is maintained in its own directory.

## Repository structure

- `backend/` — Python application, model training, prediction, and data directory
- `frontend/` — web user interface
- `aqi frontend.zip` — archived frontend bundle

## Getting started

The repository does not yet provide a complete root-level setup guide or a single command to run both applications. Review the individual frontend and backend dependencies, configure API credentials locally, and start each component using its own development instructions.

Do not commit API keys, model-provider tokens, private datasets, or local environment files.

## Validation and limitations

Air-quality indices are jurisdiction-specific and must be calculated using the correct pollutant breakpoints and averaging periods. Do not treat a simple rescaling of a third-party provider's category as a CPCB-equivalent AQI. Model quality should be reported only with reproducible evaluation data, a documented train/test strategy, and clear limitations.

Before presenting this as a reliable advisory tool, validate the AQI calculation, test the data pipeline, document model performance, add API error handling, and review all health-related wording.

## Author

**Manu Shankar** — [GitHub](https://github.com/manushankar008) · [LinkedIn](https://www.linkedin.com/in/manu-shankar-1607ma2005)
