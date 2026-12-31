# 01. Setup

## Tools to install
- Python 3.10 to 3.12
- Node.js (current LTS)
- PostgreSQL 15 or newer, with pgAdmin if you want a visual tool
- Git and a shared GitHub repository
- VS Code with the Python extension (Jupyter or Colab for experiments only)

## Steps
1. Create the `cryptoshield` folder with the structure from file 00.
2. Initialise Git. Add the data, artifacts, virtual environment, node modules and `.env` to the ignore list.
3. Create a Python virtual environment (`python -m venv venv`) and activate it.
4. List the packages in `requirements.txt`, then install with `pip install -r requirements.txt`.
5. Once everything works, lock package versions so all members match.

## Python packages
| Purpose | Packages |
|---------|----------|
| Data | numpy, pandas |
| ML | scikit-learn, xgboost, joblib |
| Deep learning | torch (CPU build is enough) |
| API | fastapi, uvicorn, python-multipart |
| Database | sqlalchemy, psycopg, python-dotenv |
| Reports | reportlab |
| Testing | pytest, httpx |

## Dataset
1. Search Kaggle for "Elliptic Data Set" (publisher ellipticco). A free account is needed.
2. Download and extract into `data/raw/`.
3. Confirm you have the features, classes and edge list CSV files.

After downloading, the project needs no paid API or live blockchain.

## Git rules for the team
- One branch per feature, merge through pull requests.
- Never commit the dataset, passwords or trained models.

## Done when
- [ ] All members can activate the environment
- [ ] Dataset files are in place
- [ ] PostgreSQL is running
