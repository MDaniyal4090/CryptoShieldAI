# 05. Database (PostgreSQL)

## Tables

### transactions
| Column | Type | Note |
|--------|------|------|
| tx_id | big integer | Primary key |
| time_step | integer | Indexed |
| label | integer | 1, 0 or -1 |
| split | short text | train, validation, test, unlabelled |
| ml_probability | decimal | |
| anomaly_score | decimal | |
| risk_score | decimal | Indexed |
| risk_level | short text | Indexed |

### reviews
| Column | Type | Note |
|--------|------|------|
| id | integer | Primary key, automatic |
| tx_id | big integer | Links to transactions |
| decision | text | suspicious, cleared, needs more info |
| note | text | Maximum 1000 characters |
| created_at | date and time | Automatic |

## Files to create in `backend/`
| File | Responsibility |
|------|----------------|
| database | Connection and sessions |
| models | Table definitions (SQLAlchemy) |
| seed | Load predictions into the database |

## Steps
1. Create a database user and a database named `cryptoshield`.
2. Put the connection address and password in `.env`.
3. Define the two tables.
4. Load the predictions file in batches.
5. Check the count per risk level.

## Notes
- Do not store the 165 features in the database; read them from the dataset file when needed.
- Reloading data clears reviews, so reload before a demo, not during it.
- SQLite can be used for early development.

## Done when
- [ ] Row count matches the predictions file
