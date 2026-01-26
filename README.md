==================== FILE: docs/PROJECT_OVERVIEW.md ====================

# 📘 Project Overview

## Project Name
Student Performance Prediction – End-to-End Machine Learning Pipeline

## Problem Statement
The goal of this project is to build an end-to-end machine learning pipeline that predicts a student’s math score based on demographic and educational features such as gender, parental education, lunch type, and test preparation course.

This project demonstrates real-world ML engineering practices, covering the full lifecycle from data ingestion to deployment using Flask.

## Solution Overview
The project follows a modular, scalable, and production-aligned architecture:
- Data ingestion
- Data preprocessing and feature engineering
- Model training with selective hyperparameter tuning
- Model evaluation and comparison
- Artifact persistence using `.pkl` files
- Web-based inference using Flask

## High-Level Architecture
CSV Data → Ingestion → Train/Test Split → Transformation → Model Training → Evaluation → Artifacts → Flask App

## Key Design Principles
- Modular architecture
- Separation of concerns
- Reproducibility
- Scalability
- Production readiness

=======================================================================



==================== FILE: docs/architecture.md ====================

# Architecture Overview

## Pipeline Flow
1. Raw data is ingested from CSV
2. Data is split into train and test sets
3. Preprocessing pipeline is applied
4. Multiple ML models are trained
5. Best model is selected based on R² score
6. Artifacts are saved
7. Flask app performs inference

## Why This Architecture
- Easy debugging
- Clear responsibility per module
- Industry-aligned ML workflow
- Ready for scaling and deployment

=======================================================================



==================== FILE: docs/data_ingestion.md ====================

# Data Ingestion Module

## File
src/components/data_ingestion.py

## Responsibility
- Reads raw CSV dataset
- Performs train-test split
- Stores processed data as artifacts

## Key Function
### initiate_data_ingestion()
- Loads dataset
- Splits into train/test
- Saves CSV files for downstream components

## Why It Matters
Separates raw data handling from ML logic and ensures reproducibility.

=======================================================================



==================== FILE: docs/data_transformation.md ====================

# Data Transformation Module

## File
src/components/data_transformation.py

## Responsibility
- Feature engineering
- Missing value handling
- Encoding categorical features
- Scaling numerical features

## Key Functions
### get_data_transformer_object()
Creates a ColumnTransformer with:
- Median imputation + scaling for numerical features
- Mode imputation + one-hot encoding for categorical features

### initiate_data_transformation()
- Applies preprocessing
- Converts data to NumPy arrays
- Saves preprocessor as `preprocessor.pkl`

## Outputs
- train_arr
- test_arr
- preprocessor.pkl

=======================================================================



==================== FILE: docs/model_trainer.md ====================

# Model Trainer Module

## File
src/components/model_trainer.py

## Responsibility
- Train multiple ML models
- Apply hyperparameter tuning selectively
- Evaluate and compare model performance

## Models Used
- Linear Regression
- Random Forest
- Gradient Boosting
- CatBoost

## Key Function
### initiate_model_trainer()
- Trains models
- Uses GridSearchCV for sklearn-compatible models
- CatBoost trained without GridSearch
- Returns R² score report

=======================================================================



==================== FILE: docs/utils.md ====================

# Utilities Module

## File
src/utils.py

## Responsibility
Houses reusable helper functions used across modules.

## Key Functions
### save_object(file_path, obj)
- Saves Python objects as `.pkl`
- Ensures directory creation

### load_object(file_path)
- Loads saved objects

### evaluate_models()
- Applies conditional hyperparameter tuning
- Trains models
- Evaluates using R² score

=======================================================================



==================== FILE: docs/app.md ====================

# Flask Application

## File
app.py

## Responsibility
- Load trained model and preprocessor
- Render HTML UI
- Accept user inputs
- Perform predictions

## Routes
- `/` → Input form
- `/predict` → Prediction output

## Why Flask
Simple, lightweight framework for ML inference.

=======================================================================



==================== FILE: docs/glossary.md ====================

# Glossary

**Artifact**  
Saved output such as trained models or preprocessors

**Preprocessor**  
Pipeline that transforms raw data into ML-ready format

**Hyperparameter**  
Configuration setting that controls model behavior

**Pickle (.pkl)**  
Serialized Python object format

**GridSearchCV**  
Technique for hyperparameter tuning using cross-validation

=======================================================================
