# Mining Environmental and Behavioral Risk Factor Associations in Qatar Traffic Accidents

**DSAI 4102 — Applied Data Mining**

| Team member | Student ID |
|---|---|
| Jahan Elsaid | 60100358 |
| Syed Umar Sadiq | 60302575 |
| Fariha Aslam | 60306249 |

## Problem Statement

Qatar has a pretty high road fatality rate relative to its population, but things like extra patrols, signage, or speed cameras are expensive to put everywhere at once. If certain combinations of road type, weather, time of day, and accident reasons show up specifically in severe or fatal accidents, that gives decision-makers a clear way to prioritize.

**Research question:** What conditions co-occur with severe accidents, and how do they differ from normal accidents overall?

## Data and Methodology

**Dataset:** The Accident dataset from [Qatar’s Open Data Portal](https://www.data.gov.qa) includes timestamps, weather, road status and type, classification, reason, city, zone, street, severity, death count, and the at-fault driver’s birth year and nationality group.

- **Cleaning and preprocessing.** We’ll clean up missing values, bin timestamps into time-of-day categories, and convert birth years into age groups.
- **Frequent pattern mining.** We’ll apply Apriori and/or FP-Growth to the categorical attributes to extract association rules whose consequent is an accident severity level. We’ll compare how the rule set changes as we adjust the minimum support and confidence thresholds.
- **Clustering.** We’ll use k-modes or hierarchical clustering on the categorical attributes to see whether cities or zones have distinct accident profiles, such as nighttime accidents on wet roads or daytime accidents at intersections.
- **Anomaly detection, time permitting.** We’ll flag zones or combinations of conditions with unusually high accident counts relative to comparable zones and use the results as a check on the association rules.

## Evaluation Metrics

| Method | Evaluation criteria |
|---|---|
| **Association rules** | Measure support, confidence, and lift. Use lift as the main criterion. |
| **Threshold sensitivity** | Count how many rules survive at each minimum support threshold (`minsup`) and identify where the rule count drops sharply. |
| **Algorithm comparison** | Compare the runtime of Apriori and FP-Growth as the number of transactions increases. The dataset contains approximately 1.2 million records. |
| **Anomaly detection** | Manually inspect the top *k* flagged zones because the dataset has no labeled anomalies. Where feasible, compare flagged counts with a statistical baseline for similar streets, zones, or time periods. |
| **Clustering** | Use the silhouette score to select the number of clusters, *k*. Check whether each cluster’s typical accident profile can be described in one clear sentence. |

## Data Mining Rationale

This project follows the pattern discovery route. We aim to identify which combinations of conditions recur disproportionately alongside severe accidents. These combinations are unknown in advance and can be hard to see in aggregate statistics.

The final deliverable is a set of findings that a traffic authority could use to prioritize interventions. For example, the analysis could identify combinations of zones, times, and weather conditions that warrant targeted enforcement.

## Expected Results and How We’ll Question Them

We expect certain combinations, such as wet roads at night on particular road types, to co-occur with severe or fatal outcomes more often than expected based on the overall frequency of those outcomes. This would produce a lift above 1. We also expect clustering to reveal two or three distinct accident profiles tied to different combinations of zones, times, and road conditions.

1. **Check sensitivity to minimum support.** Test whether high-lift rules survive across multiple support thresholds. Treat rules that appear at only one threshold as fragile.
2. **Account for common conditions.** Use lift alongside support and confidence to assess whether the association exceeds what we would expect from the overall frequency of the severity level.
3. **Inspect anomalies and clusters.** Manually review the top *k* flagged zones and check whether each cluster has a coherent, interpretable profile.
4. **Check stability across years.** Where possible, split the data by year and test whether the same rules hold across time periods. Treat rules that disappear in a different split as less reliable.
## Part 3: Clustering, anomaly check and independent validation

**Notebook:** `clustering_validation.ipynb`
**Inputs (repo root):** `accidents_cleaned.zip`, `holdout_validation.csv`
**Outputs:** figures and CSVs are written to `part3_outputs/`

### What it does
1. **Independent validation of the association rules:** permutation test (V1), road-type missingness strata (V2), the 12AM / hour-0 check (V3), and bin-edge sensitivity (V4).
2. **Clustering A:** zone profiles, Ward hierarchical vs K-Means, k chosen by silhouette.
3. **Clustering B:** k-modes on accident-level categorical data (fitted on a 40,000-accident sample, applied to all rows).
4. **Anomaly check:** zones with more severe accidents than similar zones (binomial test with Benjamini-Hochberg correction).

### How to run
```
pip install -r requirements.txt
jupyter notebook clustering_validation.ipynb
```
Run all cells from the top. It takes about 2 minutes. The random seed is fixed (42).

### Notes
- Clusters use context features only. Severity is never a clustering input.
- Severity is measured given that an accident occurred. There is no exposure data, so results are not a measure of how dangerous a place is to drive in.
- Thresholds are our own choices and are logged in the notebook and in `DECISIONS.md`.
- Drafted with AI assistance (Claude); reviewed and understood by the part 3 owner.