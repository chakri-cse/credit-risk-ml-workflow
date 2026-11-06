# Model Development and Validation

[Back to the workflow overview](../README.md)

## Candidate models and tuning

The workflow develops baseline and challenger models against the same binary delinquency objective. The source identifies two model families. It leaves the baseline assignment, selected model, hyperparameter values, and search procedure unspecified.

| Model family | Method |
| --- | --- |
| Random Forest | Builds a collection of randomized decision trees and aggregates their predictions. [Breiman, Random Forests](https://www.stat.berkeley.edu/~breiman/randomforest2001.pdf). |
| XGBoost | Builds a boosted tree ensemble by adding trees in successive rounds to optimize an objective. [XGBoost, Introduction to Boosted Trees](https://xgboost.readthedocs.io/en/stable/tutorials/model.html). |

The development loop evaluates candidate models, adjusts hyperparameters, and validates the tuned candidates. Tuning choices are part of development. A fair final comparison uses consistent evaluation conditions and data held apart from fitting, feature selection, and tuning. This is a general evaluation principle. The source gives the checks and leaves the actual split and validation protocol unspecified. [scikit-learn, Cross-validation and test-set separation](https://scikit-learn.org/stable/modules/cross_validation.html).

## Validation metrics

| Check | What it measures |
| --- | --- |
| ROC AUC | The area under the receiver operating characteristic curve. It summarizes how well scores rank events above non-events across thresholds when higher scores indicate greater event risk. [scikit-learn, ROC AUC](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.roc_auc_score.html). |
| KS | The maximum absolute difference between the cumulative score distributions for events and non-events. Larger separation indicates stronger discrimination on the evaluation population. [SciPy, Two-sample KS statistic](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ks_2samp.html). |
| Gini | A rescaling of binary ROC AUC, computed as `2 × AUC − 1`. It expresses the same ranking information on a different scale. [scikit-learn, ROC AUC and Gini](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.roc_auc_score.html#notes). |
| Bad-rate separation | Observed event rates across score bands. The rates show how observed risk changes across the score range. Band counts and adequate outcome follow-up matter when interpreting the rates. |
| Confusion matrix | Counts of true positives, false positives, true negatives, and false negatives at a classification threshold. The positive class is the 90+ DPD event. [scikit-learn, Confusion matrix](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.confusion_matrix.html). |
| Stability and overfitting | Whether results remain consistent across relevant evaluation populations and how development performance compares with performance on independent observations. |

Discrimination measures assess ranking. A confusion matrix answers a cutoff-specific question, and score-band bad rates describe observed outcomes in those bands. The workflow names these checks without publishing scores, acceptance criteria, or a decision cutoff.

## Selection, review, and deployment

1. **Select the candidate.** Weigh performance, stability, explainability, and business acceptance together.
2. **Review before implementation.** Present validation results, stability, key risk drivers, and expected business impact to the reviewing stakeholders. Their approval precedes deployment.
3. **Integrate scoring into credit decisioning.** The workflow identifies real-time and batch scoring as possible modes. The implementation details and any downstream decision rules are outside the publication scope.

Continue to [Monitoring and model maintenance](monitoring.md).
