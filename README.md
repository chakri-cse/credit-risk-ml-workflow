# Credit Risk Machine Learning Workflow

This repository documents an end-to-end lending scorecard workflow for estimating whether a borrower will reach **90 or more days past due within 12 months**. It traces how credit bureau and application data become model inputs, how the delinquency outcome is defined, and how candidate models are evaluated, approved, deployed, and monitored.

## Workflow at a glance

![Credit risk workflow showing data preparation and feature engineering, parallel target design, feature selection, model training and validation, approval and deployment, and monitoring with a feedback loop.](assets/credit-risk-workflow.svg)

The diagram is a publication-safe redraw of the source workflow. This repository contains methodology documentation and the redrawn diagram. Employer and client identifiers, source-system details, portfolio figures, data, code, and fitted model artifacts are outside its publication scope. The 90+ DPD event and 12-month horizon describe the documented modeling task.

## 1. Data sources and preparation

The workflow starts with raw credit bureau reports in XML or JSON and application-level records with borrower and loan attributes. Preparation converts the source records into structured database tables suitable for feature development. Application fields describe the available inputs. The feature examples below describe candidate predictors.

## 2. Feature engineering

The workflow transforms credit history into measures of recent repayment behavior and broader credit exposure. Features are conceptually anchored to the information available at scoring time. Historical feature windows look backward, while the outcome window looks forward.

| Feature family | Examples from the workflow |
| --- | --- |
| Delinquency history | Maximum days past due (DPD) over the prior 3, 6, and 12 months, counts of accounts with 30+ and 90+ DPD, and months since the last delinquency. |
| Credit bureau profile | Active loan count, total outstanding balance, credit utilization, recent inquiry count, and age of the oldest loan. |

## 3. Target design

The target is binary. Assign `1` when a borrower reaches **90+ DPD at any point in the next 12 months**. Assign `0` when the event is absent over an adequately observed outcome window. An incomplete window requires explicit handling before a negative label can be assigned.

Two analyses inform different parts of the definition.

- **Roll-rate analysis** tracks movement between delinquency buckets across snapshots. The pattern of improvement, persistence, and worsening around the 90-DPD boundary informs the event threshold. The 90–119 DPD bucket starts at that boundary, and more severe buckets also qualify as 90+ DPD.
- **Vintage analysis** groups loans by booking cohort and compares their performance at the same months on book (MOB). The change in delinquency as cohorts mature informs the choice of a 12-month outcome horizon.

See [Data, features, and target design](docs/data-and-target.md) for the timing distinction, labeling boundary, and interpretation of both analyses.

## 4. Feature selection

The workflow includes eight complementary techniques. They address signal quality, redundancy, and relevance from different angles.

| Technique | Purpose |
| --- | --- |
| Constant and near-constant screening | Identify features with little variation across records. |
| High missing-rate screening | Review sparse features and assess whether missingness itself carries reliable information. |
| Correlation screening | Reduce redundant inputs among strongly correlated features. |
| Information Value (IV) | Summarize how a binned feature separates event and non-event observations. |
| Univariate and bivariate analysis | Inspect each feature's distribution and its relationship with the target. |
| Minimum Redundancy Maximum Relevance (mRMR) | Favor variables that add target relevance while limiting redundancy with selected features. |
| Permutation importance | Measure how a fitted model's evaluation score changes after shuffling a feature. |
| Boruta | Compare observed feature importance with importance from shuffled shadow features. |

See [Feature selection methodology](docs/feature-selection.md) for interpretation and the implications of correlated inputs and leakage.

## 5. Model development and tuning

The workflow compares baseline and challenger candidates and identifies **Random Forest** and **XGBoost** as model families. A random forest aggregates predictions from randomized trees. XGBoost's tree boosting builds an additive ensemble in successive rounds. Hyperparameter tuning and validation form a feedback loop to improve generalization and check for overfitting. See [Model development and validation](docs/model-development.md#candidate-models-and-tuning) for model references and the scope of the comparison.

## 6. Validation and final selection

The workflow checks **ROC AUC**, **Kolmogorov–Smirnov (KS)**, and **Gini** for score discrimination, and examines observed bad-rate separation across score bands. A confusion matrix shows classification errors at a chosen cutoff. Stability and overfitting checks complement these measurements. Final model selection weighs predictive performance, stability, explainability, and business acceptance. See [Validation metrics](docs/model-development.md#validation-metrics) for what each measure captures.

## 7. Stakeholder review and deployment

Stakeholders review the selected model's performance, stability, key risk drivers, and expected business impact before approving implementation. After approval, the model is integrated into credit decisioning for scoring. The workflow identifies real-time and batch scoring as delivery modes. See [Selection, review, and deployment](docs/model-development.md#selection-review-and-deployment) for the approval boundary and scoring handoff.

## 8. Monitoring and feedback

Monitoring tracks approval rates, bad rates, 30+ and 90+ DPD rates, score distributions, and the **Population Stability Index (PSI)**. It compares production inputs and scores with a development reference to detect shifts. The business review considers risk selection, defaults, and portfolio growth. Material changes in the population or deteriorating performance can lead to a cutoff adjustment or model redevelopment. Redevelopment sends the workflow back to the data and feature stages.

See [Monitoring and model maintenance](docs/monitoring.md) for the distinction between distribution drift, outcome performance, and changes to the decision policy.

## Repository guide

| Path | Contents |
| --- | --- |
| [`assets/credit-risk-workflow.svg`](assets/credit-risk-workflow.svg) | Redrawn workflow diagram. |
| [`docs/data-and-target.md`](docs/data-and-target.md) | Input preparation, feature windows, target construction, roll rates, and vintages. |
| [`docs/feature-selection.md`](docs/feature-selection.md) | Screening, feature relevance, model-based methods, and interpretation. |
| [`docs/model-development.md`](docs/model-development.md) | Candidate models, tuning, validation, selection, approval, and deployment. |
| [`docs/monitoring.md`](docs/monitoring.md) | Performance metrics, drift, business review, and maintenance decisions. |
