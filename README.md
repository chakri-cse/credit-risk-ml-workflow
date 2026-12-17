# Credit Risk ML Workflow

An end-to-end credit risk scorecard workflow, drawn from my work at an NBFC: from raw bureau data to a monitored model in production.

> **Note:** Diagrams only; no real customer data. Code examples coming soon.

![Full credit risk workflow](images/00-full-workflow.webp)

---

## 1. Key Terms

![Key terms](images/01-key-terms.png)

| Term | Meaning |
|------|---------|
| **NBFC** | Non-Banking Financial Company. An Indian lender that is not a bank, similar to a US non-bank lender. |
| **PQ-PL** | Pre-Qualified Personal Loan. Offered to existing customers who have already been screened by a model. |
| **MSME** | Micro, Small and Medium Enterprises. Loans to small businesses. |
| **LAP** | Loan Against Property. A loan secured by the borrower's property. |
| **Scorecard** | A model that scores how risky a borrower is. |
| **PD** | Probability of Default. The chance that a borrower stops paying. |
| **DPD** | Days Past Due. How late a payment is; 90+ DPD means seriously late. |
| **AUC / Gini** | How well a model separates good borrowers from bad ones. |
| **PSI** | Population Stability Index. Checks whether new borrowers look different from the ones the model learned on. |

## 2. Portfolios

![Portfolios](images/02-portfolios.png)

The company is an NBFC offering home and housing loans, personal loans through branch and digital channels, secured MSME loans (LAP), and unsecured used car loans. I worked on three of those portfolios: PQ Personal Loan, MSME Loan and Micro-Loan. My role was to build and monitor the credit risk scorecards for them.

## 3. Data Sources & Pipeline

![Data sources and pipeline](images/03-data-pipeline.png)

The raw inputs were TransUnion bureau files (XML/JSON), bank statement files, and application-level data such as customer demographics and loan details. Data engineering pipelines landed these in AWS S3 and loaded them into Snowflake, where we turned them into structured tables and engineered features: delinquency, credit bureau and bank statement features. Every feature uses only data available before the application date, so nothing leaks from the future.

## 4. Target Definition

![Target definition](images/04-target-definition.png)

A customer is labelled bad (1) if they reach 90+ DPD within the next 12 months, and good (0) otherwise. Roll rate analysis showed 90+ DPD is the right cut-off: about half of customers at 90–119 DPD roll forward to worse buckets, and recovery drops sharply after that. Vintage analysis showed bad rates stabilise after month 12 on book, so we chose a 12-month performance window.

## 5. Feature Selection

![Feature selection](images/05-feature-selection.png)

We started with 1,000–1,500 raw features and narrowed them to 30–40 final model features. The steps removed constant and high-missing features, dropped one of each highly correlated pair, and then ranked what was left using Information Value, univariate and bivariate analysis, mRMR, permutation importance and Boruta. The result is a small set of features that are predictive, stable and not redundant.

## 6. Model Development

![Model development](images/06-model-development.png)

We built baseline and challenger models with Random Forest, XGBoost and LightGBM, tuned their hyperparameters, and validated them on train, test and out-of-time (OOT) samples using AUC, KS, Gini, bad-rate separation and stability checks. The final model was chosen on performance, stability, explainability and business acceptance, then reviewed with stakeholders and clients. After approval it ran in shadow mode before being deployed for real-time or batch scoring in the credit decisioning system.

## 7. Explainability

![Explainability with SHAP](images/07-explainability.png)

We used SHAP to explain every individual score. For each declined applicant, SHAP surfaces the top risk drivers, which we turned into plain-language decline reasons. Business stakeholders reviewed these reasons so they made sense to underwriters and customers.

## 8. Monitoring

![Monitoring](images/08-monitoring.png)

Power BI dashboards tracked approval rate, bad rate, 30+ and 90+ DPD, PSI/CSI and score distribution, with alerts when drift crossed set limits. If PSI crossed the alert threshold or bad rates rose, we rolled back to the previous model version in the model registry. When performance dropped for good, we recalibrated the cut-offs or rebuilt the model.

## 9. MLOps

![MLOps](images/09-mlops.png)

All development, from data prep to model building, ran in SageMaker Studio Lab with Jupyter notebooks. We turned the workflow into a reusable pipeline covering data prep, feature selection, training, validation and monitoring. That cut the time to build a new scorecard from 6 weeks to 2.
