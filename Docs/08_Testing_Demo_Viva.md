# 08. Testing, Demo, Viva and Literature Review

## Run order
1. Load and check data
2. Train the classifier
3. Train the anomaly detectors
4. Score all transactions
5. Load the database
6. Start the backend
7. Start the frontend

If you retrain, repeat steps 4 to 6.

## Test checklist
| Area | Check |
|------|-------|
| Data | Splits do not overlap |
| Models | Saved models load and give the same result |
| API | Valid ID works, unknown ID and bad file are rejected |
| Database | Counts match predictions |
| Frontend | Filters, paging, upload, review, download |

## Demo (about 5 minutes)
1. Problem and dataset
2. Dashboard overview
3. Open one High transaction
4. Save a review and download the report
5. Upload a small file
6. Show real metrics and limitations

## Likely viva questions
- **Why not accuracy?** The classes are imbalanced.
- **Why split by time?** We predict future transactions from past ones.
- **How is fraud detected?** A trained classifier compares feature patterns with labelled examples; anomaly detectors flag unusual rows for review.
- **Why was it flagged?** Features are anonymised, so we show scores and unusual features.
- **Is it real time?** No, it works on stored data and uploaded files.
- **Does it prove fraud?** No, a human must review it.

## Literature review (required by course guidelines)
| Paper | Relevance |
|-------|-----------|
| Weber et al. (2019), Anti-Money Laundering in Bitcoin, arXiv:1908.02591 | Introduces the Elliptic dataset |
| Lorenz et al. (2020), Detecting money laundering in Bitcoin with label scarcity, arXiv:2005.14635 | Limits of anomaly detection |
| Chen and Guestrin (2016), XGBoost, arXiv:1603.02754 | Boosting method |
| Liu, Ting and Zhou (2008), Isolation Forest, IEEE ICDM | Anomaly method |

Read them, add 3 or 4 recent papers, and write for each: problem, method, result, limitation.

## Submission checklist
- [ ] Results come from the real dataset
- [ ] Objectives, scope and literature review included
- [ ] Limitations stated
- [ ] Every member can explain the pipeline
