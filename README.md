# Student Performance Prediction — End-to-End ML Pipeline

An end-to-end, modular machine learning project that predicts student exam performance from demographic and academic background features. Built as an installable Python package (`src/mlproject`) with reproducible data versioning via **DVC** and local experiment tracking via **MLflow**.

## System Architecture

```text
[ Raw Dataset (raw.csv) ]
           │
           ▼  (Tracked via DVC: artifacts/raw.csv.dvc)
┌─────────────────────────────────────────────────────────────────────────┐
│                     MODULAR ML PIPELINE (src/mlproject)                 │
│                                                                         │
│  ┌────────────────┐    ┌─────────────────────┐    ┌──────────────────┐  │
│  │ Data Ingestion │───▶│ Data Transformation │───▶│  Model Trainer   │  │
│  │ (Train/Test)   │    │ (preprocessor.pkl)  │    │   (model.pkl)    │  │
│  └────────────────┘    └─────────────────────┘    └────────┬─────────┘  │
│                                                            │            │
│                                                            ▼            │
│                                                   ┌──────────────────┐  │
│                                                   │ MLflow Tracking  │  │
│                                                   │ (mlflow.db / UI) │  │
│                                                   └──────────────────┘  │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │
                                     ▼
                           ┌──────────────────┐
                           │ Inference Script │
                           │     (app.py)     │
                           └──────────────────┘
```

## MLflow Experiment Tracking

![MLflow UI](screenshots/mlflow_ui.png)

## Key Features
- **Exploratory Data Analysis & Prototyping (`notebook/`):** Analyzed feature distributions, correlations, and baseline regression models before refactoring into production modules.
- **Modular Pipeline Components (`src/mlproject/components/`):**
  - `data_ingestion.py`: Loads raw data and generates reproducible train/test splits (`artifacts/train.csv`, `artifacts/test.csv`).
  - `data_transformation.py`: Builds preprocessing pipelines (missing-value imputation, encoding, scaling) and serializes `artifacts/preprocessor.pkl`.
  - `model_tranier.py`: Trains and evaluates multiple regression models (including **CatBoost** and Scikit-Learn regressors), saving the top model to `artifacts/model.pkl`.
- **Custom Logging & Exception Handling:** Centralized execution logs (`logger.py`) and detailed error tracebacks (`exception.py`).
- **Data Versioning & Experiment Tracking:** Tracked dataset snapshots with **DVC** (`raw.csv.dvc`) and logged parameters, metrics, and model artifacts locally with **MLflow**.

## Repository Structure

```text
ML_Project_DS/
├── .dvc/                       # DVC configuration
├── artifacts/
│   ├── raw.csv.dvc             # DVC-tracked dataset metadata
│   ├── train.csv               # Training split
│   ├── test.csv                # Testing split
│   ├── preprocessor.pkl        # Serialized feature preprocessing pipeline
│   └── model.pkl               # Serialized best-performing regression model
├── notebook/
│   ├── 1 . EDA STUDENT PERFORMANCE  (1).ipynb
│   ├── 2. MODEL TRAINING.ipynb
│   └── data/raw.csv
├── screenshots/
│   └── mlflow_ui.png           # Local MLflow experiment tracking screenshot
├── src/mlproject/
│   ├── components/
│   │   ├── data_ingestion.py
│   │   ├── data_transformation.py
│   │   └── model_tranier.py
│   ├── exception.py
│   ├── logger.py
│   └── utils.py
├── app.py                      # Pipeline execution & inference entry point
├── requirements.txt            # Project dependencies
├── setup.py                    # Local package installation setup
└── template.py                 # Automated project scaffolding script
```

## Setup & Local Execution

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/AKASH-1-KUMAR/ML_Project_DS.git](https://github.com/AKASH-1-KUMAR/ML_Project_DS.git)
   cd ML_Project_DS
   ```

2. **Create a virtual environment and install dependencies:**
   ```bash
   conda create -n mlproj python=3.10 -y
   conda activate mlproj
   pip install -r requirements.txt
   ```

3. **Run the pipeline:**
   ```bash
   python app.py
   ```

4. **Launch MLflow UI locally to inspect logged runs and metrics:**
   ```bash
   mlflow ui
   ```
   Open `http://localhost:5000` in your browser.