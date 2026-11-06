# Monitoring and Model Maintenance

[Back to the workflow overview](../README.md)

Monitoring asks whether the scored population is changing, whether observed credit outcomes are moving, and whether the decision process is meeting its business objectives. The source names the measures and responses. Monitoring frequency, alert thresholds, portfolio figures, and operational procedures are outside the publication scope.

## Performance and decision monitoring

| Measure | What it tracks |
| --- | --- |
| Approval rate | The share of the defined decision population that receives approval. Interpret changes in the context of application mix and decision policy. |
| Bad rate | The share of eligible observations with the defined adverse outcome. For the 12-month target, compare cohorts with adequate follow-up and a consistent outcome definition. |
| Delinquency rates | The incidence of delinquency under the reporting definition, including 30+ and 90+ DPD measures. Comparisons require consistent exposure age, population, and denominators. |
| Score distribution | The share of scored observations across score ranges. This is available before full repayment outcomes mature. |
| Population Stability Index (PSI) | The size of a distribution shift relative to a reference population, using fixed bins or categories. |

A snapshot 90+ DPD rate describes delinquency status at a point in time. The modeled bad rate captures whether 90+ DPD occurred at any point during the 12-month window. The reporting convention determines which measure is being compared.

## Drift monitoring

The workflow compares the production population with a development reference. Feature distributions describe shifts in model inputs, and score distributions describe shifts in model outputs. A distribution shift can be observed before outcomes mature. Assessing a change in discrimination or observed risk requires corresponding outcome data.

For PSI, use the same bins in both periods. For bin `i`, let `p_i` be its current share and `q_i` its reference share. Sum `(p_i − q_i) × ln(p_i / q_i)` across bins. Zero shares require a defined handling rule before the logarithm is evaluated. A PSI value describes distribution movement. Its interpretation depends on the reference population and the bins. [SAS Model Manager, Performance Monitoring](https://documentation.sas.com/api/collections/mdlmgrcdc/v_055/docsets/mdlmgrug/content/mdlmgrug.pdf?locale=en).

## Business review and feedback

The business review asks how the score supports risk selection, delinquency and default management, and portfolio growth. Approval trends and credit outcomes can move when the applicant mix or lending policy changes, so the review considers those changes alongside model behavior. [OCC, Retail Lending handbook](https://occ.gov/publications-and-resources/publications/comptrollers-handbook/files/retail-lending/pub-ch-retail-lending.pdf).

The maintenance response depends on what has changed. Adjusting a cutoff changes how the decision policy acts on model scores. Redevelopment returns to the data, feature, and model development stages and re-enters validation and review.
