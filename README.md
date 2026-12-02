# Mining Risk-Factor Associations in Qatar Traffic Accidents

DSAI 4102 Applied Data Mining, Fall 2026, UDST

We look for recorded conditions (who, where, when) that occur disproportionately with severe or fatal traffic accidents in Qatar's open accident data, and then test whether those patterns hold up. The data contain recorded accidents only, so all findings describe **severity given that an accident happened**. They do not measure the chance of having an accident or show what causes one.

| Team member | Main contribution |
|---|---|
| Jehan Elsaid | Data cleaning, EDA, limitations |
| Fariha Aslam | Association-rule mining and interpretation |
| Syed Umar Sadiq | Robustness checks, clustering, zone screening |

## Data

Source: [Accident dataset, Qatar Open Data](https://www.data.gov.qa/explore/dataset/accident/information/) (dataset id `accident`). A copy of the workbook we used is in this repository as `accident.xlsx`. The live portal may have changed since.

- 1,000,500 rows, 2020-2025, representing 1,211,799 cases. `TOTAL` is the number of cases a row represents, so counts are sums of `TOTAL`, not row counts.
- Mining population: 870,017 rows = 908,064 cases with known road-accident severity. Severe = heavy injury or fatal: 3,083 cases (0.34%).
- Excluded from mining: 303,285 cases with missing severity and 450 non-traffic cases.
- Weather and road status are blank for over 99% of cases, so environmental factors cannot be tested. Road type is blank for 29.9% of mining cases.

## How to run

Python 3.11 or newer.

```bash
python -m pip install -r requirements.txt
```

Open each notebook and run all cells from the top with a fresh kernel, in this order:

| Step | Notebook | Reads | Writes |
|---|---|---|---|
| 1 | `QAccidents.ipynb` | `accident.xlsx` | `accidents_cleaned.zip` (member `accidents_cleaned.csv`, keep this name) |
| 2 | `association_rule_mining.ipynb` | `accidents_cleaned.zip` | rule tables and figures (CSV/PNG in the repository root), including `holdout_clean.csv` |
| 3 | `clustering_validation.ipynb` | `accidents_cleaned.zip` | tables and figures in `part3_outputs/` |

`accidents_cleaned.zip` is included, so steps 2 and 3 can be run without step 1. Random seed is 42 throughout.

## Main files

- `final_rules.csv`, `rule_funnel.csv/png`: the 141 context rules reduced to 11 stable rules.
- `support_confidence_grid.*`, `support_sensitivity.png`, `algorithm_comparison.png`: support sensitivity and FP-Growth vs Apriori.
- `holdout_clean.csv/png`: hold-out check. Rules are mined on 2020-22 only and tested on 2023-25. (`holdout_validation.*` is an earlier version that selected rules using all years; use `holdout_clean`.)
- `part3_outputs/`: permutation test (V1), road-type strata (V2), hour-0 check (V3), bin-edge sensitivity (V4), zone clusters, k-modes profiles and anomaly flags.
- `DECISION.MD`: parameter choices, trade-offs and known issues.

## Key results

- 141 context rules, 42 with lift >= 1.5, 11 stable across years. All 11 pass a year-stratified permutation test, and 10 hold with road type both recorded and blank.
- Strongest rule: at-fault person under 18, severe rate 5.0% against 0.34% overall (lift 14.7).
- Hold-out: 50 rules mined on 2020-22, 33 (66%) still have lift >= 1.5 in 2023-25. The 11 final rules were selected using all years, so this supports the method, not those 11 rules.
- Time-of-day rules are unstable (overnight lift 2.97 falls to 0.91), probably due to a recording change.
- Ward and K-Means agree poorly on zone clusters at k=3 (ARI 0.06). K-modes accident profiles differ 2.2-fold in severity. 12 zones are flagged against their peers.

## Limitations

No traffic-exposure data; 25% of cases lack severity; road type is partly blank; city and zone codes have no labels; the choice of k in both clustering analyses is a judgement.

## Tools used

Claude and ChatGPT were used for code review, explanations, and drafting of documentation and the report.
