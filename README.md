# End-to-End Machine Learning & MLOps Pipeline

A modular, production-structured machine learning pipeline covering automated data ingestion, feature engineering, model training, experiment tracking with MLflow, and containerized CI/CD deployment.

## System Architecture

```text
[ Data Source ]
       │
       ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        ML DEVELOPMENT PIPELINE                          │
│                                                                         │
│  ┌────────────────┐    ┌─────────────────────┐    ┌──────────────────┐  │
│  │ Data Ingestion │───▶│ Data Transformation │───▶│  Model Trainer   │  │
│  │ (Train/Test)   │    │ (Feature Eng.)      │    │  (Scikit-Learn)  │  │
│  └────────────────┘    └─────────────────────┘    └────────┬─────────┘  │
│                                                            │            │
│                                                            ▼            │
│                                                   ┌──────────────────┐  │
│                                                   │ Model Evaluation │  │
│                                                   │   (& MLflow)     │  │
│                                                   └──────────────────┘  │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                      CI/CD & DEPLOYMENT PIPELINE                        │
│                                                                         │
│  ┌────────────┐    ┌────────────────┐    ┌────────┐    ┌─────────────┐  │
│  │   GitHub   │───▶│ GitHub Actions │───▶│ Docker │───▶│ Cloud Host  │  │
│  │   Repo     │    │    (CI/CD)     │    │ Image  │    │ (AWS/Azure) │  │
│  └────────────┘    └────────────────┘    └────────┘    └─────────────┘  │
└─────────────────────────────────────────────────────────────────────────┘
