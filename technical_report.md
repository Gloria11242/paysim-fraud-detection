# Technical Project Report

## Scope and decision context

This project studies retrospective classification of PaySim's `isFraud` labels. The proposed output is a risk ranking to support investigation prioritisation. It is not a determination of wrongdoing. No conclusion about GCB Bank performance is supported by synthetic records.

## Data and quality

The source CSV is preserved in `data/raw/`. See `results/data_profile.json` for the inspected schema, data types, summaries, missingness, duplicates, target distribution and transaction types; `results/data_quality.json` records consistency checks and cleaning decisions. Source rows are retained. Extreme values are investigated rather than automatically deleted. `step` is simulator time. Account identifiers and `isFlaggedFraud` are excluded from modeling because identifiers encourage memorisation and the flag is potentially outcome-derived.

Measured overview: 6,362,620 x 11; zero missing cells and duplicate rows; no negative amounts, invalid binary target labels or negative balances. There are 8,213 fraud labels (0.1291%). The labels occur only in TRANSFER (4,097/532,909, 0.769%) and CASH-OUT (4,116/2,237,500, 0.184%) in this copy. Median labeled-fraud amount is 441,423.44 versus 74,684.72 for legitimate transactions. See `results/eda_summary.json` for complete group summaries.

## Workflow

Exploratory plots are written by `scripts/03_exploratory_data_analysis.py`. Post-transaction balances and arithmetic discrepancies are explored but excluded from model inputs because they may not be available before processing. Inputs are transaction-time fields: amount/type, pre-transaction balances, step features and a destination-zero flag. The source order is retained for a 70/15/15 train/validation/test split, with preprocessing learned only from training data. Training retains every positive in the earliest 70% window and takes a deterministic random sample of legitimate rows up to a 600,000-row budget; validation/test remain full periods. This avoids the prior every-kth-row sampling scheme, which could miss rare labels or produce an unstable class sample. Class weighting responds to rare positives without synthesizing records. Logistic regression provides a baseline; decision tree, random forest and histogram gradient boosting provide nonlinear comparisons. Gradient boosting iterations and learning rate are tuned against validation PR-AUC. A validation threshold with at least 80% precision is selected when attainable and then frozen for test evaluation.

## Evaluation and interpretation

Gradient Boosting was selected based on its validation PR-AUC of 0.7851, outperforming logistic regression (0.1603), decision tree (0.6706), and random forest (0.7053).

A classification threshold of 0.9902 was selected using the validation set, targeting a minimum precision of 80%. This threshold was then frozen and applied to the test set.

At the selected threshold, the model achieved:

- Accuracy: 99.88%
- Precision: 93.97%
- Recall: 75.42%
- F1-score: 83.68%
- ROC-AUC: 99.88%
- PR-AUC: 90.47%

The test confusion matrix recorded 3,023 true positives, 985 false negatives, 194 false positives, and 950,191 true negatives.

At the default threshold of 0.5, recall increased to 98.03%, but precision decreased to 20.55%. This illustrates the trade-off between detecting more fraud cases and limiting false alerts. Threshold selection should therefore reflect investigation capacity and the relative costs of missed fraud and false positives.

Feature importance identified `oldbalanceOrg`, `amount`, and `type` as the three most influential features in the fitted model. These scores describe model reliance under the importance method used; they do not establish causal relationships.

The evaluation has important limitations. Fraud prevalence differs substantially between the validation period (562 fraud cases) and test period (4,008 fraud cases). In addition, account overlap exists across the transaction-level splits: 1,898 accounts in the test set were also present in training. Consequently, the test results should not be interpreted as account-independent performance or as a reliable estimate of deployment performance.

The model has not been validated on real institutional banking data. Its scores are not calibrated probabilities, and the selected threshold is based on this synthetic validation period. Account-held-out evaluation, temporal drift analysis, probability calibration, institution-specific validation, and assessment against operational alert-capacity and cost requirements are necessary before any deployment consideration.

## Limitations and recommendations

This project uses synthetic transaction data and simulator-generated fraud labels. Its results should not be assumed to generalise to real banking environments. Transaction-level splits also contain account overlap, and temporal differences in fraud prevalence may affect evaluation. The selected threshold is based on a synthetic validation period, and model scores have not been calibrated as probabilities.

Before operational use, further work should include account-held-out evaluation, temporal drift analysis, probability calibration, validation against institution-specific outcomes, and assessment of model risk, fairness, investigation costs and alert-handling capacity.

The model should be treated as an investigation-support tool, not as proof of criminal activity.