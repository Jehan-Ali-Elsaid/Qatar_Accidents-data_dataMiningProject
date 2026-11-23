# Mining risk-factor associations in Qatar traffic accidents

**DSAI 4102 Applied Data Mining — Fall 2026**  
**Documentation updated:** 23 November 2026

This project investigates which recorded conditions occur disproportionately with severe or fatal traffic accidents in the analyzed Qatar dataset. It combines cleaning and exploratory data analysis (EDA), association-rule mining, categorical and zone-profile clustering, and exploratory zone anomaly screening.

The deliverable is a set of interpretable patterns and review candidates. The data contains recorded accidents and aggregate frequencies, so the findings concern **severity among recorded accidents with known severity**. They do not estimate the probability of having an accident or establish that a characteristic causes one.

| Team member | Student ID | Main contribution shown in the project materials |
|---|---|---|
| Jahan Elsaid | 60100358 | Data cleaning, EDA, and limitations |
| Syed Umar Sadiq | 60302575 | Additional robustness checks, clustering, and zone screening |
| Fariha Aslam | 60306249 | Association-rule mining and interpretation |

## 1. Current implementation status

| Component | Current status |
|---|---|
| Original cleaning notebook | `QAccidents(1).ipynb` preserves all rows and frequencies and writes the cleaned ZIP. The attached original has 21 cells. |
| Latest cleaning/EDA code | The 23 November pasted snapshot adds four EDA plotting blocks. It has not been supplied as a replacement `.ipynb`; integrate those cells into the working notebook before claiming that its EDA is included. |
| Association notebook | Mines combined severe/fatal and fatal-only rules, compares thresholds/algorithms, builds a selection funnel, and exports the temporal handoff. |
| Clustering notebook | Runs V1–V4 sensitivity checks, zone clustering, k-modes profiles, and peer/overall zone screening. |
| Methodological review | Identified holdout contamination, restricted k selection, row/case sampling differences, and wording/export issues. These are documented in [Decision.md](Decision.md), not silently treated as fixed. |
| Presentation | Updated to describe cleaning and the four EDA views, including additional age/time and zone plots in an appendix. Presentation wording changes do not alter notebook execution. |

The original README used the broader environmental/behavioral framing. Weather and road-status coverage is insufficient for strong environmental conclusions, so the current description emphasizes recorded contextual associations.

## 2. Dataset and units

**Source:** [Accident dataset, Qatar Open Data](https://www.data.gov.qa/explore/dataset/accident/information/), dataset identifier `accident`.

**Source download:** [official CSV export](https://www.data.gov.qa/api/explore/v2.1/catalog/datasets/accident/exports/csv). The portal is live; a fresh download may differ from the workbook analyzed here. Preserve source attribution and check the dataset's current redistribution terms when sharing data.

The earlier cleaning provenance log identifies the Ministry of Interior as the source. The workbook contains 16 original fields, including accident year/hour, road and accident categories, location codes, severity, death count, the recorded perpetrator's birth year and nationality group, and `TOTAL`. The data gives a year and hour rather than a full accident date.

| Dataset measure | Snapshot value |
|---|---:|
| Stored raw rows | 1,000,500 |
| Cases represented by `TOTAL` | 1,211,799 |
| Recorded years | 2020–2025 |
| Known-road-severity rows used for mining | 870,017 |
| Known-road-severity represented cases | 908,064 |
| Heavy-injury or fatal cases | 3,083 |
| Fatal cases | 788 |
| Severe/fatal share within the mining population | 0.3395% |

`TOTAL` is a case-frequency count. A row can represent more than one case. Use row counts to describe file structure and sums of `TOTAL` to describe case frequencies. `SOURCE_ROW` identifies an input record position, not an individual accident.

The mining subset excludes 303,285 represented cases with missing severity and 450 explicitly non-traffic cases. They remain in the full cleaned export. The 2025 subset is much smaller than previous years; complete annual coverage has not been established.

The SHA-256 of the analyzed workbook, checked against the original provenance log, is:

```text
e05295192da5b8097f649ec2118e9b6a11dbbcdfe89d96f89625d5dd95c157b4
```

## 3. Files and execution order

Place the working files in the project directory. The code uses specific relative filenames.

| Run order | Working filename | Input | Main output |
|---|---|---|---|
| 1 | `QAccidents(1).ipynb` | `accident.xlsx`, or `upload/accident.xlsx` | `accidents_cleaned.zip` |
| 2 | `association_rule_mining.ipynb` | `accidents_cleaned.zip` | Rule tables/figures and `holdout_validation.csv` |
| 3 | `clustering_validation.ipynb` | `accidents_cleaned.zip` and `holdout_validation.csv` | Tables/figures in `part3_outputs/` |
| Documentation | `Decision.md` | Implemented choices and review findings | Rationale, parameters, trade-offs, and open corrections |
| Environment | `requirement.txt` | Needed Python packages | Installation specification |

The supplied raw file is named `accident(1).xlsx`. Copy or rename it to `accident.xlsx`, or explicitly change the cleaning notebook's input path. Similarly, if starting from `accidents_cleaned(1).zip`, copy or rename it to `accidents_cleaned.zip`. The later notebooks expect the ZIP in the working directory, not automatically in `upload/`.

Keep the internal member name **`accidents_cleaned.csv`** unchanged. Both later notebooks open that member explicitly. Regenerate `holdout_validation.csv` from the same cleaned input before running Part 3; do not mix handoffs from different data snapshots.

The supplied notebooks refer to `DECISIONS.md`. This expanded document is `Decision.md`, as requested. Update those documentation references when preparing the repository; do not assume the names are interchangeable on every filesystem.

## 4. Environment setup

Use **Python 3.11 or newer**, with Python 3.12 recommended for consistency with the review runtime. Install the supplied package list using its exact singular filename:

```bash
python -m pip install -r requirement.txt
```

For a separate environment on Windows, run these commands from the project directory:

```powershell
python -m venv .venv
.venv\Scripts\python -m pip install --upgrade pip
.venv\Scripts\python -m pip install -r requirement.txt
.venv\Scripts\python -m notebook
```

On macOS/Linux, use `.venv/bin/python` instead of `.venv\Scripts\python`.

| Package | Why the code needs it |
|---|---|
| `numpy` | Frequency expansion, masks, numerical calculations, sampling |
| `pandas` | Tables, cleaning, grouping, CSV/Excel handling, one-hot encoding |
| `matplotlib` | EDA and result figures |
| `seaborn` | Imported by the supplied cleaning code; retain while that import remains |
| `scipy` | Sparse matrices, Fisher tests, binomial tails, chi-square tests, rank calculations |
| `scikit-learn` | Scaling, Ward/K-Means, PCA, silhouette, ARI; install name differs from `sklearn` |
| `openpyxl` | Excel workbook reader used by pandas |
| `mlxtend` | FP-Growth and Apriori |
| `kmodes` | Categorical k-modes clustering |
| `notebook`, `ipython` | Local notebook interface and the code's `IPython.display` import |

Standard-library modules such as `zipfile`, `pathlib`, `time`, `warnings`, `itertools`, and `textwrap` do not need separate pip entries. No GPU or deep-learning framework is required.

The core versions are pinned in `requirement.txt`; notebook-interface versions have bounded ranges. In particular, mlxtend 0.25.0 declares pandas at least 2.3.3, NumPy at least 2.3.5, scikit-learn at least 1.8.0, SciPy at least 1.16.3, and Matplotlib at least 3.10.8. The file respects those requirements. Earlier execution checks used pandas 2.2.3, so do not describe the new installation specification as a byte-identical copy of that earlier environment. Re-run the notebooks after installing the resolved environment and compare with the snapshot checks below.

Open each notebook and run cells from the top with a fresh kernel. Old saved outputs can conceal missing execution dependencies. Runtime and RAM depend on the machine; dense transaction and rule matrices are the main memory costs. Notebook `%pip install` cells are convenience installers, not complete environment specifications; use `requirement.txt` as the project installation reference.

## 5. Cleaning and EDA

The cleaning code:

1. Normalizes field names, trims whitespace, and converts literal blanks to missing values.
2. Validates `TOTAL` and preserves its case frequencies and all source rows.
3. Preserves city leading zeros and marks specified location/year placeholders unavailable.
4. Converts source hours to 0–23 and four six-hour periods.
5. Estimates age from year minus birth year, accepts 0–110, and creates seven age bands.
6. Maps four traffic-severity labels while keeping missing, non-traffic, and unmapped states separate.
7. Checks row preservation, weights, derived-field consistency, and age/hour ranges.
8. Exports the full cleaned population.

Severe/fatal means `HEAVY_INJURY` or `FATAL`; simple and light injury are known non-severe outcomes. Unknown severity remains unknown. `DEATH_COUNT` supports auditing and is not substituted for the categorical severity label.

The latest cleaning snapshot includes these EDA plots:

| Plot | Population and interpretation |
|---|---|
| Missingness heatmap by year | All represented cases; each cell is a weighted missing-case percentage. |
| Severity composition by year | All represented cases; Unknown and Non-traffic remain separate categories. |
| Age band × time period | Known-severity cases; severe/fatal share with group counts; cells below 100 cases are hidden. |
| Zone case volume versus severe share | Known-severity cases; zones with at least 1,000 cases; log horizontal axis and five highest-share labels. |

These plots currently use all years and are descriptive. If their findings guide candidate selection or tuning, a subsequent evaluation using the same later years is not untouched.

**Integration still needed in the supplied original notebook:** put the shared EDA setup and chart cells after `display(check_missing(clean, checked_columns))`, with the `clean.to_csv(...)` export moved to a final cell. The pasted snapshot's EDA headings are shifted, the assertions occur after the plots, and the success print is duplicated. Keep prose in Markdown cells. A heading mentions a road-type rate chart, but its plotting code is absent; do not claim that this fifth chart is implemented.

Missing road type is **22.958% of all raw represented cases** versus **29.916% of known-severity mining cases**. Both figures are correct for their respective denominators. Weather is missing for **99.880% of raw represented cases** and the recorded weather subset contains no severe/fatal cases in the analyzed snapshot. Strong weather-risk conclusions are therefore unsupported.

## 6. Association rules

The notebook one-hot encodes eight fields and expands transactions by `TOTAL`. It mines severe/fatal and fatal-only target rules using FP-Growth, with Apriori as an algorithm comparison.

| Setting | Implemented value |
|---|---|
| Main minimum joint support | 0.0001 |
| Maximum itemset length | 4, including the target; at most 3 antecedent items |
| Context-only fields | Road type, time period, age band, nationality group, city, zone |
| Minimum context-rule antecedent count | 200 represented cases |
| Minimum fatal-rule antecedent count | 100 represented cases |
| Final lift floor | 1.5 |
| Fisher/BH threshold in final funnel | q < 0.01 |
| Combination improvement threshold | At least 1.2 times the best proper sub-rule's lift |
| Year check | At least 100 antecedent cases per tested year; Wilson lower bound above baseline |
| Full-period stability variation | Maximum/minimum yearly lift at most 3 for Stable |
| Period comparison | 2020–2022 versus 2023–2025 |

For antecedent A and severity target S, support is the weighted share satisfying both, confidence is the weighted severe share within A, and lift is that confidence divided by the overall severe share. A lift of 2 describes twice the baseline severe share within recorded known-severity cases; it does not mean twice the probability of having an accident.

Threshold sensitivity uses four support settings and six confidence settings. The runtime comparison uses 10k–200k sampled transactions, support 0.001, maximum itemset length 3, seed 42, and Apriori low-memory mode. These benchmark parameters differ from main mining.

**Validation limitation:** candidate rules are discovered using the full period before the earlier/later comparison. Training-only stability labels do not repair that candidate leakage. The current “holdout” CSV is a retrospective temporal comparison. A fresh confirmatory analysis must split before mining and freeze the training-period rules and tuning decisions.

## 7. Clustering, robustness, and zone screening

| Component | Implemented approach |
|---|---|
| V1 | 1,000 within-year severity-label permutations over fixed rule candidates, with a min-p adjustment. |
| V2 | Recalculate stable-rule lift within recorded-road-type and missing-road-type strata. |
| V3 | Compare midnight with hours 1–5 and recalculate overnight patterns excluding midnight. |
| V4 | Shift age/time boundaries and split the 0–17 group. |
| Zone clustering | Weighted zone profiles plus log case volume, rare-category filtering, median filling, StandardScaler, Ward and K-Means for k=2–8. |
| Zone eligibility | At least 1,000 known-severity cases. |
| Zone k selection | Best Ward silhouette among k ≥ 3, giving k=3 in the checked run; k=2 is excluded despite its higher silhouette. |
| Zone stability | Ward/K-Means ARI and 30 subsamples of 80% of stored rows. |
| Accident profiles | K-modes using five categorical fields with explicit `UNKNOWN`, fitted to 40,000 weighted sampled rows and applied to the full population. |
| Zone screening | Leave-one-zone-out peer severe rate, binomial tail probabilities, BH correction, and an overall-baseline comparison. |
| Flag criteria | q < 0.05, observed/expected ratio ≥1.5, and at least 10 severe cases. |

Severity is excluded from clustering inputs and analyzed afterwards. This prevents direct target construction, but does not provide external validation. V1–V4 are robustness checks on the same data, even though the notebook currently calls them independent validation.

The k-modes sample is weighted **row** sampling without replacement, not a simple sample of represented cases. Cao initialization in kmodes 0.12.2 uses one initialization despite the requested `n_init=2`. Zone subsampling also operates on rows, and the current resample imputation differs from the original profile imputation. See [Decision.md](Decision.md) for details and proposed corrections.

## 8. Outputs actually written by the supplied code

### Cleaning

- `accidents_cleaned.zip`, containing `accidents_cleaned.csv`.
- The latest cleaning EDA displays charts in the notebook; it does not currently save them to named PNG files.

### Association analysis in the working directory

CSV exports:

- `support_confidence_grid.csv`
- `recording_bias_check.csv`
- `improvement_check.csv`
- `final_rules.csv`
- `rule_funnel.csv`
- `holdout_validation.csv`

Figure exports:

- `support_confidence_grid.png`, `algorithm_comparison.png`
- `support_sensitivity.png`, `severe_context_rules.png`
- `fatal_context_rules.png`, `rule_funnel.png`
- `year_stability_survivors.png`, `holdout_validation.png`

The `outputs` dictionary also names `year_stability_summary.csv`, `algorithm_comparison.csv`, `context_rules_tested.csv`, and `fatal_context_rules_tested.csv`, but no loop writes them in the supplied notebook. They are intended exports, not guaranteed existing files.

### Part 3 in `part3_outputs/`

| Section | CSV exports | Figure exports |
|---|---|---|
| V1 | `v1_permutation_test.csv` | `v1_permutation.png` |
| V2 | `v2_roadtype_strata.csv` | `v2_roadtype_strata.png` |
| V3 | `v3_hour0_check.csv` | `v3_hour0.png` |
| V4 | `v4_bin_sensitivity.csv` | `v4_bin_sensitivity.png` |
| Zone clustering | `clusters_A_silhouette.csv`, `clusters_A_zone_assignments.csv`, `clusters_A_summary.csv` | `clusters_A_silhouette.png`, `clusters_A_overview.png` |
| K-modes | `clusters_B_summary.csv` | `clusters_B_elbow.png`, `clusters_B_severity.png` |
| Screening | `anomaly_zones.csv` | `anomaly_zones.png` |
| Summary | `part3_summary.csv` | — |

## 9. Checked results for this snapshot

These are reproducible descriptive outputs from the reviewed versions, not guarantees for a new dataset or independently confirmed discoveries.

| Check | Recorded result |
|---|---|
| Original cleaning reproduction | Regenerated cleaned CSV matched the supplied CSV in every column. |
| Context-rule funnel | 141 candidates; 42 after lift; 42 after q; 27 after sub-rule improvement; 11 after the full-period stability label. |
| Earlier/later comparison | 41 candidates have early-period lift ≥1.5; 26 retain it later. |
| Training-stability-labelled subgroup | 38 training-stable candidates; 25 retain later-period lift ≥1.5. Candidate leakage remains. |
| Fixed-candidate permutation check | All 11 full-period stable rules pass the current adjusted check; this is not a full-pipeline error-control claim. |
| Road-type strata | 10 of 10 eligible stable rules meet lift ≥1.5 in both strata. The external-road rule is Not applicable, although current notebook output reports 10/11. |
| Overnight lift | 2.97 early versus 0.91 later; excluding hour 0 gives 2.99 versus 0.74. |
| Zone clustering | 78 eligible zones; k=3 gives Ward silhouette about 0.370, K-Means about 0.169, and ARI about 0.06. Ward k=2 silhouette is about 0.562. |
| Zone subsampling stability | Mean ARI about 0.91, SD 0.23, minimum 0.06; the mean alone hides poor runs. |
| K-modes profiles | k=3; severe/fatal shares about 0.25%–0.55%. |
| Zone screening | 12 flags against peers; 13 against the overall baseline. These are candidates for review, not labelled true anomalies. |

## 10. Limitations and next work

- Repair candidate selection before describing later years as unseen evaluation data.
- Account for the earlier rule search when interpreting multiple-testing outputs.
- Justify k=3 relative to k=2 and check screening sensitivity to cluster choices.
- Correct row-versus-case sampling descriptions and the Cao restart claim.
- Report missingness and excluded severity explicitly; leave missing outcomes unknown.
- Confirm 2025 coverage and any changes in recording. A changing hour distribution does not establish a logging change.
- Verify geographic code mappings and the meaning of the age/perpetrator fields before naming places or describing young records as drivers.
- Obtain traffic exposure data before attempting accident-incidence or driving-risk estimates.
- Complete the latest notebook integration, missing exports, and manual review of flagged zones.

## 11. Reporting and attribution

Use case counts, denominators, parameters, and limitations consistently in the report and presentation. Include the official dataset link and accessible code/data links. Each team member should be able to explain the full workflow and the decisions in [Decision.md](Decision.md).

The earlier README disclosed Claude assistance for Part 3. ChatGPT assisted with code review, EDA suggestions, presentation updates, and these documentation files. Retain an accurate account of the assistance actually used and verify all submitted content. Do not claim manual validation or completed code corrections that are still pending.

For package installation, use [requirement.txt](requirement.txt). For the detailed decision record, use [Decision.md](Decision.md).
