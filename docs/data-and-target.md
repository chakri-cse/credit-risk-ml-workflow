# Data, Features, and Target Design

[Back to the workflow overview](../README.md)

## Source records and preparation

| Input | Documented content | Role in the workflow |
| --- | --- | --- |
| Credit bureau reports | Raw bureau records in XML or JSON. | Source for account history, delinquency, balances, credit utilization, and inquiries. |
| Application records | Application-level borrower and loan details. | Application context for scorecard development. |

Preparation converts the raw bureau and application records into structured database tables. The source establishes this transformation at the workflow level. Table schemas, record linkage rules, and the final feature inventory are outside the scope of this repository.

## Feature engineering and timing

| Signal | Example | What it summarizes |
| --- | --- | --- |
| Delinquency severity | Maximum DPD in the previous 3, 6, or 12 months. | The most severe observed delinquency in each lookback window. |
| Delinquency breadth | Counts of accounts with 30+ DPD and 90+ DPD. | How many accounts crossed each severity threshold in the applicable history. |
| Delinquency recency | Months since the last delinquency. | How recently delinquency was observed. |
| Borrowing and exposure | Active loan count and total outstanding balance. | The volume of active borrowing and outstanding obligations. |
| Utilization | Credit utilization percentage. | Usage relative to available credit under the applicable balance and limit definitions. |
| Credit seeking | Number of recent inquiries. | The frequency of recent credit inquiries. |
| Credit history length | Age of the oldest loan. | The length of observed borrowing history. |

A feature snapshot uses information available at the scoring reference point. A label uses subsequent repayment performance. For example, a prior 12-month maximum DPD and the next 12-month 90+ DPD event use windows on opposite sides of that reference point. Keeping post-score information out of predictors is a general leakage control. [scikit-learn, Data leakage](https://scikit-learn.org/stable/common_pitfalls.html#data-leakage).

The exact reference date, reporting delays, aggregation rules, and feature-specific missing-value conventions are unspecified. The examples describe the intended signals at the methodology level.

## Binary outcome

| Label | Interpretation |
| --- | --- |
| `1` | The borrower reaches 90 or more days past due at least once during the following 12 months. |
| `0` | The borrower has adequate outcome observation and never reaches 90 DPD within that window. |

The label represents whether an event occurs during the window, so an observed qualifying event still counts if the borrower subsequently cures. An unobserved event and a fully observed non-event are different states. An observation that ends early without a recorded event requires an explicit eligibility or censoring rule. The source gives the event and horizon. The observation start convention, follow-up cadence, early payoff treatment, and attribution across multiple loans are unspecified.

## Roll rates inform the delinquency threshold

A roll-rate matrix compares delinquency states at two snapshots. Rows are starting buckets and columns are later buckets. With account-count weighting, a cell is the share of the observed accounts in its starting bucket that end in the corresponding later bucket. The worse-bucket cells describe roll-forward, better-bucket cells describe roll-back, and the diagonal describes remaining in the same bucket. As a pair of snapshots, the matrix describes endpoint transitions. The binary target separately considers events anywhere in the window. [OCC, Roll Rate Models in the Student Lending handbook, Appendix D](https://occ.gov/publications-and-resources/publications/comptrollers-handbook/files/student-lending/pub-ch-student-lending.pdf).

The documented analysis examines the transition pattern around 90 DPD. The 90–119 DPD band supplies the lower boundary for the 90+ DPD event, which also includes more severe delinquency. The roll-rate table's snapshot interval serves the transition analysis. The label's horizon comes from the target definition.

## Vintage analysis informs the outcome horizon

Vintage analysis groups loans by booking period and compares cohorts at the same elapsed **months on book (MOB)**. Comparing the same loan ages helps distinguish cohort behavior from differences in the amount of follow-up. The workflow examines how quickly the delinquency curves develop and how much incremental movement occurs after month 12 to inform the 12-month outcome horizon. [OCC, Retail Lending handbook](https://occ.gov/publications-and-resources/publications/comptrollers-handbook/files/retail-lending/pub-ch-retail-lending.pdf).

MOB is the age of a booked loan. The label horizon is the duration of forward observation from the defined outcome reference point. Aligning them in an implementation requires a documented date convention.

Continue to [Feature selection methodology](feature-selection.md).
