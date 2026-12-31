# 03. Fraud Classifier (Scikit-learn and XGBoost)

## Concept
Supervised classification: the model learns from transactions already labelled licit or illicit, then predicts the probability that another one is illicit.

## Files to create in `ml/`
| File | Responsibility |
|------|----------------|
| metrics | Shared evaluation functions |
| train_ml | Train, compare and save the classifier |

## Models to compare
| Model | Role | Note |
|-------|------|------|
| Logistic Regression | Simple baseline | Needs scaled features |
| Random Forest | Strong on this dataset | Balanced class weights |
| XGBoost | Boosted trees | Weight the illicit class higher |

## Steps
1. Take labelled train and validation data.
2. Handle imbalance with class weights.
3. Train all three models.
4. Compare them on validation using PR-AUC.
5. Keep the best one.
6. Choose the decision threshold that gives the best F1 on validation.
7. Evaluate once on the test set.
8. Save the model and threshold together, and save the metrics to a file.

## Metrics
| Metric | Meaning |
|--------|---------|
| Precision | Of flagged transactions, how many were really illicit |
| Recall | Of illicit transactions, how many were caught |
| F1 | Balance of precision and recall |
| PR-AUC | Ranking quality for the rare class |
| Confusion matrix | Counts of correct and wrong decisions |

Do not use accuracy as the main result.

## Common mistakes
- Tuning on the test set
- Random splitting
- Reporting scores on training data

## Note for the report
Performance drops in later time steps, around step 43, when a dark market shut down. Discuss it as a limitation.

## Done when
- [ ] Comparison table of three models
- [ ] Model, threshold and metrics saved in `artifacts/`
