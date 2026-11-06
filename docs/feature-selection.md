# Feature Selection Methodology

[Back to the workflow overview](../README.md)

The workflow identifies eight techniques for screening candidate predictors. They answer different questions about data quality, separation, redundancy, and contribution to a model. The source describes a set of techniques. It leaves their execution order, thresholds, and final selected features unspecified.

## Coverage and redundancy

| Technique | What to examine | Interpretation |
| --- | --- | --- |
| Constant and near-constant screening | Distinct values, dominant-value frequency, or numeric variance. | A constant feature cannot distinguish observations. A near-constant feature can still represent a rare, meaningful condition, so its prevalence and behavior matter. |
| High missing-rate screening | The share of records with missing values and how missingness behaves. | High missingness limits direct coverage. A missingness signal is useful only if it is reliably available and its relationship with the target generalizes. |
| Correlation screening | Pairs of strongly correlated candidate features. | Overlapping measurements can add redundancy. Availability, coverage, and interpretability help decide which representative to retain. |

## Distribution and target relevance

**Univariate analysis** examines one feature at a time, including its distribution and summary statistics. **Bivariate analysis** compares a feature with the binary outcome, for example by looking at event rates across categories or numeric bands. Counts alongside rates help distinguish well-populated groups from sparse ones.

**Information Value (IV)** measures separation between the event and non-event distributions across bins of one feature. For bin `i`, let `g_i` be its share of all non-events and `b_i` its share of all events. One consistent sign convention uses `ln(g_i / b_i)` as weight of evidence and sums `(g_i − b_i) × ln(g_i / b_i)` across bins for IV. The result depends on the binning and the treatment of zero class shares. Exceptionally strong separation warrants a check for post-outcome information or proxies for the label. [SAS, Computing the Weight of Evidence and Information Value](https://support.sas.com/documentation/cdl/en/prochp/68141/HTML/default/prochp_hpbin_details03.htm).

**Minimum Redundancy Maximum Relevance (mRMR)** balances association with the target against overlap with already selected variables. The original approach uses mutual information to express relevance and redundancy. It helps prioritize predictors that contribute distinct signal. [Peng, Long, and Ding, 2005](https://pubmed.ncbi.nlm.nih.gov/16119262/).

## Model-based checks

**Permutation importance** shuffles one feature and measures the change in a fitted model's evaluation score. Repeated shuffles show how variable that estimate is. The result depends on the model, dataset, and scoring metric. Correlated inputs can substitute for each other, making each appear less important when shuffled on its own. [scikit-learn, Permutation feature importance](https://scikit-learn.org/stable/modules/permutation_importance.html).

**Boruta** is a wrapper that compares real feature importance with the importance of shuffled copies, called shadow features. The original algorithm uses a random forest and repeats this comparison to identify features with evidence of relevance. Its objective is to find all relevant variables, so its output can include overlapping predictors. [Kursa and Rudnicki, 2010](https://www.jstatsoft.org/article/view/v036i11).

## Validation boundary

As a general methodological safeguard, data-derived transformations and feature selection that inform model fitting belong within the training data or training folds. If importance scores influence which variables are retained, the data used for that choice are part of model development. An independent final evaluation then measures the resulting pipeline. These principles describe how to interpret the workflow. Its actual split design and feature retention decisions are outside the public documentation. [scikit-learn, Data leakage during preprocessing and feature selection](https://scikit-learn.org/stable/common_pitfalls.html#data-leakage).

Continue to [Model development and validation](model-development.md).
