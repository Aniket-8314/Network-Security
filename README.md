# Network Security — Phishing Detection ML Pipeline

An end-to-end machine learning pipeline for detecting phishing URLs/websites using modular data ingestion, validation, transformation, and model training components.

## Pipeline Stages (`main.py`)

1. **Data Ingestion (`data_ingestion.py`):** Loads source phishing data and creates train/test splits.
2. **Data Validation (`data_validation.py`):** Validates dataset structure against schema rules in `data_schema/`.
3. **Data Transformation (`data_transformation.py`):** Preprocesses features into model-ready artifacts.
4. **Model Training (`model_trainer.py`):** Trains and evaluates classification models with logging (`networksecurity/logging/`) and custom exception handling (`networksecurity/exception/`).

## Tech Stack

- **Language:** Python
- **Data & Tracking:** MongoDB (`push_data.py`), MLflow (`mlflow.db`)
- **Packaging & Containers:** `setup.py`, `Dockerfile`, GitHub Actions (`.github/`)

## Local Setup

```bash
pip install -r requirements.txt
python main.py
```
