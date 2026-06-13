# AgroCitrus AI 🍊🤖

AI-powered platform for drought prediction, crop monitoring, and agricultural decision support for citrus crops in Colombia.

This project combines Climate Data, Data Engineering, Machine Learning, and Computer Vision to help farmers anticipate drought conditions, optimize irrigation, and identify crop health issues using satellite, meteorological, and image data.

---

## Project Goals

- Predict drought risk using historical and forecast climate data.
- Generate irrigation and agricultural recommendations.
- Detect crop stress and diseases using computer vision.
- Build an end-to-end modern data platform using Azure, Databricks, FastAPI, React, and Machine Learning.

---

## Technology Stack

### Data Engineering

- Python
- Azure Data Lake Storage Gen2
- Databricks
- Delta Lake
- Medallion Architecture
- Parquet
- Pandas

### Machine Learning

- Scikit-Learn
- XGBoost
- Random Forest
- MLflow

### Backend

- FastAPI
- REST APIs
- Docker

### Frontend

- React
- TypeScript
- Tailwind CSS

### Data Sources

- NASA POWER API
- IDEAM
- ONI (Oceanic Niño Index)
- Sentinel Satellite Data (Future Phase)

---

# Solution Architecture

```mermaid
flowchart TD

A[NASA POWER API] --> B[Python Ingestion]
C[IDEAM] --> B

B --> D[Azure Data Lake]

D --> E[Bronze Layer]
E --> F[Silver Layer]
F --> G[Gold Layer]

G --> H[Machine Learning Models]

H --> I[FastAPI]

I --> J[React Frontend]

J --> K[Farmer Dashboard]
```

---

# Medallion Architecture

```mermaid
flowchart TD

A[Raw Climate Data] --> B[Bronze]

B --> C[Silver]

C --> D[Gold]

D --> E[Machine Learning Features]
```

---

# AI Components

## AI #1 - Drought Prediction

Objective:

Predict drought risk for citrus crops.

Input Variables:

- Precipitation
- Temperature
- Humidity
- Evaporation
- Rainfall Frequency
- Climate Indicators

Models:

- XGBoost
- Random Forest

Output:

- Low Risk
- Medium Risk
- High Risk

---

## AI #2 - Agricultural Recommendation Engine

Objective:

Generate recommendations based on climate and drought forecasts.

Examples:

- Activate irrigation
- Reduce fertilizer application
- Increase monitoring frequency
- Schedule field inspections

---

## AI #3 - Computer Vision (Future Phase)

Objective:

Analyze crop images and identify potential issues.

Use Cases:

- Water stress
- Leaf discoloration
- Disease symptoms
- Pest damage
- Nutrient deficiencies

Models:

- YOLO
- EfficientNet
- Azure AI Vision

---

# Development Roadmap

```mermaid
flowchart LR

A[Phase 1 - Data Ingestion] --> B[Phase 2 - Azure Data Lake]

B --> C[Phase 3 - Databricks Medallion]

C --> D[Phase 4 - Drought Prediction AI]

D --> E[Phase 5 - FastAPI]

E --> F[Phase 6 - React Dashboard]

F --> G[Phase 7 - Computer Vision]

G --> H[Phase 8 - Docker Deployment]
```

---

# Repository Structure

```text
agrocitrus-ai/

├── data/
│   ├── bronze/
│   ├── silver/
│   └── gold/
│
├── notebooks/
│
├── src/
│   ├── ingestion/
│   ├── transformations/
│   ├── ml/
│   └── api/
│
├── frontend/
│
├── docs/
│   ├── architecture/
│   └── diagrams/
│
├── tests/
│
├── README.md
├── requirements.txt
└── docker-compose.yml
```

---

## Current Status

🚧 In Development

Current focus:

- NASA POWER API integration
- Climate data ingestion
- Azure Data Lake setup
- Databricks Medallion Architecture
- Initial drought prediction model

---

## Author

Juan David Ardila

Mechanical Engineer | Software Engineering MSc | Data Engineer

Specialized in Data Engineering, Cloud Analytics, Machine Learning, and Business Intelligence.
