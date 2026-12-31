# CryptoShield AI: Developer Guide

## Goal
Classify Bitcoin transactions as licit or potentially illicit, flag unusual ones, give each a risk score, and show results on a dashboard with downloadable investigation reports.

## Guide files (follow in order)
| File | Covers |
|------|--------|
| 01_Setup.md | Tools, environment, dataset |
| 02_Data_Pandas_NumPy.md | Loading, cleaning, splitting |
| 03_ML_Sklearn_XGBoost.md | Fraud classifier |
| 04_Deep_Learning_Anomaly.md | Autoencoder, Isolation Forest, risk score |
| 05_Database_PostgreSQL.md | Tables and data loading |
| 06_Backend_FastAPI.md | API and reports |
| 07_Frontend_React_Plotly.md | Dashboard |
| 08_Testing_Demo_Viva.md | Testing, demo, viva, literature review |

## System flow
Dataset → Preprocessing → (Classifier + Anomaly detectors) → Risk score → Database → API → Dashboard

Training and bulk scoring run offline, once. The web app reads the stored results. Uploaded files are scored with the saved models.

## Project structure
```text
cryptoshield/
├── data/raw/          dataset CSV files (not in Git)
├── artifacts/         saved models, metrics, predictions
├── ml/                data, training, scoring
├── backend/           API, database, reports
├── frontend/          React app
├── tests/             automated tests
├── docs/              literature review, project report
├── requirements.txt
└── .env               local settings (not in Git)
```

## Important facts (read before starting)
1. The dataset features are **anonymised**. You do not know which one is the amount, wallet or fee. Never claim "flagged because the amount was high".
2. A user cannot type a transaction by hand. Input is a transaction ID from the dataset, or a file with the same feature columns.
3. "Illicit" is broader than fraud (scams, malware, ransomware, Ponzi schemes and more).
4. The supervised classifier is the main detector. Published work shows unsupervised anomaly detection is weak on this dataset, so use it as a "please review" signal.
5. Graph analysis is out of scope. The edge list file is not used.

## Suggested work split
| Member | Responsibility | Guides |
|--------|----------------|--------|
| Daniyal (GL) | Database, backend, integration | 05, 06 |
| Aashir | Data processing, classifier | 02, 03 |
| Hasan | Anomaly detection, risk score | 04 |
| Jazim | Dashboard, documentation | 07, 08 |

## Milestones
1. Setup complete, dataset loads.
2. Classifier trained and evaluated.
3. Anomaly detectors and risk scores ready.
4. Database filled, API working.
5. Dashboard connected to real data.
6. Report, literature review and demo ready.

## Agree on these early
Frontend and backend can work in parallel if everyone fixes these names first: transaction ID, time step, label, data split, classifier probability, anomaly score, risk score, risk level (High, Review, Low).
