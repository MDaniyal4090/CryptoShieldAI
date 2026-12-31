# 02. Data Processing (Pandas and NumPy)

## Dataset contents
| File | Content |
|------|---------|
| Features | No header row. Transaction ID, time step (1 to 49), then 165 anonymised features |
| Classes | Transaction ID and class: 1 = illicit, 2 = licit, unknown |
| Edge list | Not used |

About 203,000 transactions: roughly 4,500 illicit, 42,000 licit, the rest unknown.

## Files to create in `ml/`
| File | Responsibility |
|------|----------------|
| config | Paths, split boundaries, random seed |
| data | Load, merge, label and split |

## Steps
1. Load the features file without a header and give columns clear names.
2. Check the column count is 167.
3. Load the classes file.
4. Merge both on transaction ID (one row per transaction).
5. Convert labels: illicit = 1, licit = 0, unknown = -1.
6. Check for missing values and duplicate IDs.
7. Store features in a smaller number type to save memory.
8. Split by time step.

## Split rules
| Split | Time steps | Use |
|-------|-----------|-----|
| Train | 1 to 29 | Fit models |
| Validation | 30 to 34 | Choose model and threshold |
| Test | 35 to 49 | Final results only |

- Never split randomly: it leaks future information.
- Unknown rows are not used for training, but they are scored later.
- Transaction ID and time step are not model inputs.

## Exploration to include in the report
- Count of each class
- Illicit share per time step
- Note that the data is highly imbalanced

## Done when
- [ ] Row counts printed for every split
- [ ] Each split contains illicit examples
