# MLOps Platform Prototype (Demo)

**Live demo:** https://mishagk.github.io/MLOps-Prototype-Demo/

A prototype platform for managing the end-to-end lifecycle of ML models in one workflow, shown with a loan default dataset. It covers uploading raw files, processing data through medallion layers (bronze, silver, gold), cleaning data and creating model features.

From there it runs model competitions across algorithms and configurations, keeping the test set sealed until a model is validated, interpreted and registered. Once a version is in production, the platform supports batch and scheduled inference, monitors feature and performance drift when true outcomes arrive, and applies retraining rules that compare challenger models against the current version.

Built from a human product vision with AI-assisted development (Claude Code).

> This repository publishes a **static snapshot** of the application only. The source code is not shared. The demo uses a public dataset; it is not a real industry engagement.

## Technologies

- **Backend:** Python, FastAPI
- **Frontend:** React (npm)
- **Data:** medallion layers (bronze, silver, gold) with data contracts
- **Modeling:** scikit-learn, LightGBM, XGBoost, CatBoost, hyperparameter search
- **Operations:** model registry, batch and scheduled inference, drift monitoring, retraining rules
- **Development:** AI-assisted with Claude Code

## Dataset

Loan default dataset (`loan_applications.csv`). *TODO: add the dataset author, year, title and URL.*
