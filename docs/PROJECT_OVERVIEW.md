project_overview:
  project_name: "Student Performance Prediction – End-to-End Machine Learning Pipeline"

  problem_statement:
    description: >
      The objective of this project is to build an end-to-end machine learning
      pipeline that predicts a student’s math score based on demographic,
      educational, and test-related factors.
    features_used:
      - gender
      - parental education level
      - lunch type
      - test preparation course
    lifecycle_coverage:
      - data ingestion
      - data preprocessing
      - model training
      - model evaluation
      - model deployment using Flask

  solution_overview:
    architecture_style: "Modular, scalable, and production-aligned"
    pipeline_steps:
      - Raw data ingestion
      - Data preprocessing and feature engineering
      - Model training with selective hyperparameter tuning
      - Model evaluation and comparison
      - Artifact persistence (.pkl files)
      - Web-based inference using Flask

  high_level_architecture:
    flow:
      - CSV Dataset
      - Data Ingestion
      - Train / Test Split
      - Data Transformation (Preprocessing)
      - Model Training + Hyperparameter Tuning
      - Model Evaluation
      - Saved Artifacts (.pkl)
      - Flask Application
      - Prediction Output

  technology_stack:
    programming_language:
      - Python 3.x
    libraries_and_frameworks:
      data_processing:
        - pandas
        - numpy
      machine_learning:
        - scikit-learn
        - CatBoost
      model_serialization:
        - pickle
        - joblib
      web_framework:
        - Flask
      version_control:
        - Git

  project_structure:
    root:
      - app.py
      - artifacts/
      - src/
      - docs/
      - requirements.txt
      - README.md
    src:
      components:
        - data_ingestion.py
        - data_transformation.py
        - model_trainer.py
      core_files:
        - utils.py
        - exception.py
        - logger.py
    docs:
      - PROJECT_OVERVIEW.md
      - architecture.md
      - data_ingestion.md
      - data_transformation.md
      - model_trainer.md
      - utils.md
      - glossary.md

  key_components:
    data_ingestion:
      file: "src/components/data_ingestion.py"
      purpose: >
        Brings raw data into the ML pipeline in a controlled and reproducible way.
      responsibilities:
        - Read raw dataset (CSV)
        - Validate file existence
        - Split data into training and testing sets
        - Store split datasets as artifacts
      key_function:
        name: "initiate_data_ingestion"
        outputs:
          - train.csv
          - test.csv
          - file paths for downstream components

    data_transformation:
      file: "src/components/data_transformation.py"
      purpose: >
        Converts raw tabular data into a machine-learning-ready numerical format.
      challenges_addressed:
        - Missing values
        - Categorical strings
        - Feature scaling
      responsibilities:
        - Clean column names
        - Separate features and target
        - Handle missing values
        - Encode categorical features
        - Scale numerical features
        - Save preprocessing logic
      key_functions:
        - name: "get_data_transformer_object"
          description: >
            Creates a ColumnTransformer for numeric and categorical preprocessing.
        - name: "initiate_data_transformation"
          outputs:
            - train_arr
            - test_arr
            - preprocessor.pkl

    model_trainer:
      file: "src/components/model_trainer.py"
      purpose: >
        Trains multiple models, performs selective hyperparameter tuning,
        compares performance, and identifies the best model.
      responsibilities:
        - Split features and target
        - Train multiple regression models
        - Apply hyperparameter tuning selectively
        - Evaluate models using R² score
      models_used:
        - Linear Regression
        - Random Forest Regressor
        - Gradient Boosting Regressor
        - CatBoost Regressor
      key_function:
        name: "initiate_model_trainer"
        output: "Model score report"

    utilities:
      file: "src/utils.py"
      purpose: "Reusable helper logic across the project"
      responsibilities:
        - Save trained objects
        - Load saved artifacts
        - Evaluate models
      key_functions:
        - save_object
        - evaluate_models

    exception_handling:
      file: "src/exception.py"
      purpose: >
        Provides standardized, contextual exception handling.
      benefits:
        - File name in error
        - Line number in error
        - Clear failure reason

    logging:
      file: "src/logger.py"
      purpose: >
        Centralized logging for debugging, monitoring,
        and pipeline execution tracking.

    deployment:
      file: "app.py"
      framework: "Flask"
      purpose: "Expose trained ML model as a web-based service"
      responsibilities:
        - Load preprocessor and model
        - Render HTML form
        - Accept user input
        - Apply preprocessing
        - Generate predictions
        - Return results to UI

  final_pipeline_mental_model:
    steps:
      - Raw Data
      - Data Ingestion
      - Data Transformation (preprocessor.pkl)
      - Model Training
      - Model Evaluation
      - Saved Artifacts
      - Flask Application
      - User Prediction

  design_principles:
    - Modular code structure
    - Separation of concerns
    - Reproducibility
    - Scalability
    - Production readiness

  learning_outcomes:
    - Building real-world ML pipelines
    - Debugging production-level issues
    - Writing clean, maintainable code
    - Applying hyperparameter tuning correctly
    - Deploying ML models using Flask

  future_enhancements:
    - Model versioning
    - REST API using FastAPI
    - Dockerization
    - CI/CD integration
    - Model monitoring and logging

  conclusion: >
    This project demonstrates a complete machine learning workflow that
    integrates data science, software engineering, and deployment practices.
    It is suitable for portfolio submission, interviews, and further
    production-grade enhancements.
