
# AI Smart Agriculture | Intelligent Crop Monitoring

An AI-powered smart agriculture platform designed to integrate crop disease prediction, environmental monitoring and intelligent farming recommendations into a centralized web application.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![AI](https://img.shields.io/badge/AI-Deep_Learning-blueviolet?style=flat-square)
![Status](https://img.shields.io/badge/Status-In_Development-orange?style=flat-square)

## Overview

AI Smart Agriculture aims to support farmers in monitoring crop health, identifying crop diseases and making informed agricultural decisions.

The proposed platform combines crop leaf image analysis with environmental parameters such as temperature, humidity and soil moisture to provide crop-health insights and farming recommendations.

## Problem Statement

Traditional crop monitoring relies heavily on manual inspection, making early disease detection and environmental monitoring challenging.

This project aims to address these challenges through artificial intelligence, predictive analysis and a centralized agricultural monitoring platform.

## Proposed Features

### Farmer Module

- User registration and login
- Crop leaf image upload
- AI-based crop disease prediction
- Disease prediction confidence score
- Environmental condition monitoring
- Irrigation recommendations
- Fertilizer recommendations
- Disease-management recommendations
- Historical prediction records
- Interactive crop-health dashboard

### Administrator Module

- Registered user management
- Crop and disease information management
- Dataset management
- Prediction activity monitoring
- System statistics

## Proposed System Architecture

```mermaid
flowchart TD
    A[Farmer Dashboard] --> B[React Frontend]
    B --> C[FastAPI Backend]
    C --> D[Crop Leaf Image]
    C --> E[Environmental Data]
    D --> F[Deep Learning Model]
    F --> G[Crop Health Analysis]
    E --> G
    G --> H[Recommendation Engine]
    H --> I[Irrigation]
    H --> J[Fertilizer]
    H --> K[Disease Management]
    C --> L[(PostgreSQL Database)]
```

## AI Prediction Workflow

```mermaid
flowchart TD
    A[Crop Leaf Image] --> B[Image Preprocessing]
    B --> C[Deep Learning Model]
    C --> D[Disease Classification]
    D --> E[Confidence Score]
    E --> F[Crop Health Analysis]
    F --> G[Intelligent Recommendations]
```

## Technology Stack

| Component | Selected Technology |
| --- | --- |
| Frontend | React.js, Vite |
| Backend | FastAPI |
| Programming Language | Python |
| Database | PostgreSQL |
| Artificial Intelligence | Deep Learning |
| Containerization | Docker |
| ML Lifecycle - Planned | MLflow |
| CI/CD - Planned | GitHub Actions |
| Cloud Deployment - Planned | AWS |
| Version Control | Git, GitHub |
| Project Management | Scrum, Jira, Trello |

## AI Model Inputs and Outputs

### Inputs

- Crop leaf images
- Temperature
- Humidity
- Soil moisture

### Expected Outputs

- Healthy or diseased classification
- Disease identification
- Prediction confidence score
- Crop-health status
- Irrigation recommendations
- Fertilizer recommendations
- Disease-management suggestions

## Dataset

The project considers publicly available agricultural image datasets for model development and evaluation.

Potential dataset sources:

- PlantVillage Dataset
- Kaggle crop disease datasets

The final dataset, class distribution and model performance will be documented after evaluation.

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Prediction response time

## Proposed Project Structure

    smart-agriculture-ai/
    ├── src/
    │   ├── frontend/
    │   ├── backend/
    │   ├── ai-service/
    │   └── database/
    ├── docs/
    ├── data/
    ├── results/
    ├── reports/
    ├── .gitignore
    └── README.md

## Installation and Setup

### Prerequisites

- Python 3.10+
- Node.js and npm
- PostgreSQL
- Git
- Docker (optional)

Extract the implementation archive before running the application.

### Backend - Planned Setup

    cd src/backend
    python -m venv .venv

Activate the virtual environment on Windows:

    .venv\Scripts\activate

Install dependencies and start FastAPI:

    pip install -r requirements.txt
    uvicorn app.main:app --reload

Backend URL:

    http://127.0.0.1:8000

API Documentation:

    http://127.0.0.1:8000/docs

### Frontend - Planned Setup

    cd src/frontend
    npm install
    npm run dev

### Database Setup

    CREATE DATABASE smart_agriculture;

Configure the database connection according to the backend configuration.

The exact execution commands depend on the implementation files.

## Project Status

| Component | Last Documented Status |
| --- | --- |
| Requirements Analysis | Completed |
| System Design | Completed |
| UI Prototype | Prepared |
| Frontend Development | In Progress |
| Backend Development | In Progress |
| Database Integration | In Progress |
| AI Model Development | In Progress |
| IoT Integration | Planned |
| System Testing | Planned |
| AWS Deployment | Planned |
| CI/CD Integration | Planned |

## Development Methodology

The project follows the Agile Scrum framework, including sprint planning, backlog management, iterative development and sprint reviews.

## Future Enhancements

- Real-time IoT sensor integration
- Automated irrigation control
- Weather API integration
- Additional crop disease classifications
- Continuous ML model monitoring
- Automated model retraining
- AWS cloud deployment
- Multilingual farmer support
- Mobile application integration

## Development Team

| Team Member | Institution |
| --- | --- |
| B. Vaishnavi | KL University |
| S. Lahari Krishna | KL University |

**Project Supervisor:** Ms. G. Lavanya

**Academic Year:** 2026–2027

---

AI-driven technology for intelligent and sustainable agriculture.
