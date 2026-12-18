# Technical Project Report

## Scope and decision context

This project studies retrospective classification of PaySim's `isFraud` labels. The proposed output is a risk ranking to support investigation prioritisation. It is not a determination of wrongdoing. No conclusion about GCB Bank performance is supported by synthetic records.

## Data and quality

The source CSV is preserved in `data/raw/`. See `results/data_profile.json` for the inspected schema, data types, summaries, missingness, duplicates, target distribution and transaction types; `results/data_quality.json` records consistency checks and cleaning decisions. Source rows are retained. Extreme values are investigated rather than automatically deleted. `step` is simulator time. Account identifiers and `isFlaggedFraud` are excluded from modeling because identifiers encourage memorisation and the flag is potentially outcome-derived.

Measured overview: 6,362,620 x 11; zero missing cells and duplicate rows; no negative amounts, invalid binary target labels or negative balances. There are 8,213 fraud labels (0.1291%). The labels occur only in TRANSFER (4,097/532,909, 0.769%) and CASH-OUT (4,116/2,237,500, 0.184%) in this copy. Median labeled-fraud amount is 441,423.44 versus 74,684.72 for legitimate transactions. See `results/eda_summary.json` for complete group summaries.

## Workflow

Exploratory plots are written by `scripts/03_exploratory_data_analysis.py`. Post-transaction balances and arithmetic discrepancies are explored but excluded from model inputs because they may not be available before processing. Inputs are transaction-time fields: amount/type, pre-transaction balances, step features and a destination-zero flag. The source order is retained for a 70/15/15 train/validation/test split, with preprocessing learned only from training data. Training retains every positive in the earliest 70% window and takes a deterministic random sample of legitimate rows up to a 600,000-row budget; validation/test remain full periods. This avoids the prior every-kth-row sampling scheme, which could miss rare labels or produce an unstable class sample. Class weighting responds to rare positives without synthesizing records. Logistic regression provides a baseline; decision tree, random forest and histogram gradient boosting provide nonlinear comparisons. Gradient boosting iterations and learning rate are tuned against validation PR-AUC. A validation threshold with at least 80% precision is selected when attainable and then frozen for test evaluation.

## Evaluation and interpretation

Gradient Boosting was selected as the final model based on its highest validation Precision-Recall Area Under the Curve (PR-AUC) among the models evaluated.

The classification threshold was selected using the validation set, with a minimum precision target of 80%, and then held fixed for final test evaluation.

At the selected threshold of **0.9902**, the model achieved the following test results:

| Metric | Test result |
|---|---:|
| Accuracy | 99.88% |
| Precision | 93.97% |
| Recall | 75.42% |
| F1-score | 83.68% |
| ROC-AUC | 99.88% |
| PR-AUC | 90.47% |

The test confusion matrix contained 950,191 true negatives, 3,023 true positives, 194 false positives and 985 false negatives.

These results indicate that the model identified approximately 75% of labelled fraudulent transactions in the test period, while approximately 94% of transactions flagged by the model were labelled as fraudulent. The selected threshold reflects a precision-oriented operating point; a lower threshold would capture more fraud cases but generate more false alerts.

The evaluation should be interpreted cautiously. Fraud prevalence differs substantially between the validation and test periods. In addition, some account identifiers occur across the chronological data splits. Therefore, the test results do not represent an account-independent assessment. Account-held-out evaluation and further temporal validation are recommended before any operational use.

Feature importance is available in `results/feature_importance.csv`. These values indicate model reliance, not causal relationships or explanations of individual predictions. SHAP-based explanations have not been implemented.



## Limitations and recommendations

Several limitations should be considered before interpreting these results or applying the model in a real financial institution.

1. **Synthetic dataset:** PaySim is a synthetic mobile money dataset. Its transaction patterns and fraud labels may not fully represent real-world banking behaviour.

2. **Class imbalance:** Fraudulent transactions represent a very small proportion of the dataset. Accuracy alone is therefore insufficient for assessing model performance.

3. **Account overlap:** Some account identifiers occur across the chronological training, validation and test periods. This means the test evaluation is not account-independent. Account-held-out evaluation is recommended to assess generalisation to previously unseen accounts.

4. **Temporal variation:** Fraud prevalence differs between validation and test periods. Model performance and threshold effectiveness may change as transaction patterns evolve.

5. **Threshold limitations:** The selected threshold was optimised against a validation precision target. It is not a calibrated probability or a universally optimal operational threshold.

6. **Operational constraints:** The model has not been tested against real institutional transaction data, investigation capacity, operational costs or live processing requirements.

Before deployment, further work should include account-held-out validation, temporal drift monitoring, probability calibration, fairness assessment, explainability analysis and evaluation against institution-specific outcomes and alert-capacity requirements.

The model should be treated as a decision-support tool for prioritising transactions for investigation, not as proof of fraudulent activity.
