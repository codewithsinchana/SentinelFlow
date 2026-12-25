# SentinelFlow – System Architecture

## 1. Overview

SentinelFlow follows a modular architecture consisting of network traffic analysis, machine learning-based detection, explainability, backend services, and a frontend dashboard.

## 2. Architecture Components

### Network Traffic Layer
- Accept PCAP files for offline analysis.
- Support authorized network traffic monitoring.
- Extract network flow information.

### Data Processing Layer
- Clean and preprocess traffic data.
- Extract relevant network features.
- Prepare structured data for machine learning.

### AI Detection Layer
- Apply machine learning models to identify suspicious activities.
- Classify potential network threats.
- Generate risk scores.

### Explainability Layer
- Identify important features influencing predictions.
- Provide understandable explanations for security alerts.
- Support transparent threat investigation.

### Backend Layer
- Python-based Flask/FastAPI services.
- REST APIs for predictions, alerts, and statistics.
- Database integration for storing analysis results.

### Frontend Layer
- React-based security dashboard.
- Network activity visualization.
- Threat alerts and investigation interface.

## 3. High-Level Data Flow

```text
PCAP / Authorized Network Traffic
              |
              v
     Traffic Processing
              |
              v
       Feature Extraction
              |
              v
      ML Threat Detection
              |
              v
      Explainable Analysis
              |
              v
        Backend APIs
              |
              v
       React Dashboard
              |
              v
       Security Analyst
```

## 4. Proposed Technology Stack

| Component | Technology |
|---|---|
| Programming | Python |
| Backend | Flask / FastAPI |
| Frontend | React.js |
| Machine Learning | Scikit-learn |
| Traffic Analysis | Scapy |
| Data Processing | Pandas, NumPy |
| Visualization | Recharts |
| Database | SQLite / PostgreSQL |
| Deployment | Docker |

## 5. Security Considerations

- Process only authorized network traffic.
- Avoid storing sensitive packet payloads unnecessarily.
- Validate uploaded PCAP files.
- Secure API endpoints.
- Protect credentials and user data.

## 6. Future Improvements

- Real-time threat monitoring.
- Advanced anomaly detection.
- Additional explainability methods.
- Scalable deployment.
- Integration with security information and event management systems.

## Project Status

This document describes the proposed architecture. Individual components will be implemented and validated incrementally.
