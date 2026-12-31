# 04. Anomaly Detection and Risk Score (PyTorch, Isolation Forest)

## Concept
Unsupervised detection learns what normal (licit) transactions look like and marks those that differ.

## Files to create in `ml/`
| File | Responsibility |
|------|----------------|
| autoencoder | Network definition and reconstruction error |
| train_anomaly | Train and save both detectors |
| inference | One shared scoring function for bulk scoring and the API |
| score | Score all transactions and save results |

## Autoencoder design
- Input: 165 features
- Encoder: 165 → 64 → 16
- Decoder: 16 → 64 → 165
- Loss: mean squared error
- Start with about 30 epochs, batch size 256, Adam optimiser
- High reconstruction error means unusual

## Steps
1. Take licit rows from the training split only.
2. Fit a feature scaler on them and limit extreme values.
3. Train the autoencoder and watch the loss fall.
4. Train the Isolation Forest (about 200 trees) on the same rows.
5. Convert each raw score to a percentile against licit training rows (0 to 1).
6. Anomaly score = average of the two percentiles.
7. Save the scaler, both models and the reference scores.

## Risk score
Risk score = 100 × (w × classifier probability + (1 − w) × anomaly score)

Choose `w` between 0.5 and 1.0 using validation data.

| Level | Rule |
|-------|------|
| High | Classifier probability is at or above its threshold |
| Review | Not High, but anomaly score is 0.99 or more |
| Low | Everything else |

The risk score is used for ranking. It is not a true probability of fraud.

## Unusual features
For a detail view, list the five features furthest from normal. This describes the transaction; it does not explain the classifier's decision.

## Evaluation
Compare on the test set: classifier alone, Isolation Forest, autoencoder and combined score. If the anomaly methods are weak, report that honestly.

## Done when
- [ ] Every transaction has probability, anomaly score, risk score and level
- [ ] Predictions and metrics saved in `artifacts/`
