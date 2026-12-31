# 06. Backend (FastAPI)

## Files to create in `backend/`
| File | Responsibility |
|------|----------------|
| main | Application and endpoints |
| schemas | Shape of requests and responses |
| report | PDF investigation report |

## Endpoints
| Method | Path | Returns |
|--------|------|---------|
| GET | /api/health | Server status |
| GET | /api/stats | Totals, level counts, alerts per time step |
| GET | /api/metrics | Model results |
| GET | /api/transactions | Filtered, paged list sorted by risk |
| GET | /api/transactions/{tx_id} | Scores, unusual features, reviews |
| POST | /api/transactions/{tx_id}/reviews | Saves a decision |
| GET | /api/transactions/{tx_id}/report | PDF file |
| POST | /api/predict | Scores for an uploaded CSV |

List filters: risk level, time step, transaction ID, page, page size (maximum 100).

## Steps
1. Create the app and the health endpoint.
2. Connect the database.
3. Build the list and detail endpoints.
4. Add statistics and metrics.
5. Add reviews.
6. Add the PDF report.
7. Add CSV upload using the shared scoring function from file 04.
8. Load models once and reuse them.
9. Test every endpoint on the automatic docs page at `/docs`.

## Report contents
Transaction ID, time step, risk level, scores, data split, unusual features, reviews, date, and a statement that the output is not proof of wrongdoing.

## Upload rules
- Same layout as the features file, no header
- Limit file size (5 MB) and rows (2000)
- Reject wrong column counts and non-numeric values with a clear message

## Error handling
Return "not found" for unknown IDs and "invalid input" for bad files.

## Security note
There is no login, so run it locally only.

## Done when
- [ ] All endpoints work from `/docs`
