# Qatar traffic accidents decision log

**DSAI 4102 Applied Data Mining**  
**Updated:** 23 November 2026

This document records the choices in the cleaning, association-rule, and clustering notebooks, including the latest cleaning/EDA code shared on 23 November. It explains their purpose from a data-mining and data-science perspective and records the trade-offs that affect interpretation.

The rationale explains what each observed choice achieves. Where the source does not record the team's original motivation, the explanation is an analytical justification, not evidence of an earlier team discussion. Numerical cutoffs are analyst choices unless explicitly identified otherwise; they are not established optimal settings.

## Source versions and status

| Source | Status used in this log |
|---|---|
| `QAccidents(1).ipynb` | Original supplied cleaning notebook, 21 cells. |
| `Pasted text(20261123-113239).txt` | Latest supplied cleaning/EDA snapshot. It adds four plotting blocks, but is mixed notebook code and Markdown rather than a standalone Python script. |
| `association_rule_mining.ipynb` | Supplied association notebook, 26 cells. |
| `clustering_validation.ipynb` | Supplied clustering/robustness notebook, 35 cells. |
| Earlier `DECISIONS.md` | Retained as the provenance source for original cleaning choices. This expanded file is named `Decision.md` as requested. |

**Implemented** means visible in one of these sources. **Latest EDA snapshot** means visible in the 23 November pasted code, without claiming that the original uploaded notebook has been replaced. **Recommended correction** means identified during review but not implemented in the supplied notebooks. Changes to presentation wording do not constitute changes to the analysis code.

Cell references are zero-based and include Markdown cells. Use the section or variable name if subsequent edits change cell positions. `Q` refers to the original cleaning notebook, `A` to association rules, `C` to clustering, and `E` to the latest EDA snapshot.

## 1. Population and study design

| ID and location | Implemented decision | Data-science rationale and limitation |
|---|---|---|
| G01, all notebooks | Use the supplied Qatar Accident dataset snapshot covering recorded years 2020–2025. | A fixed input makes results auditable. The public dataset can change; the current portal is not a substitute for the exact analyzed workbook. The file alone does not establish complete 2025 coverage. |
| G02, Q6; A5; C3 | Distinguish stored rows from cases represented by `TOTAL`. | A row may aggregate several cases. Row counts describe file structure; sums of `TOTAL` describe case frequencies. Treating every row as one case would distort support, prevalence, and group comparisons. |
| G03, A3; C3 | Restrict mining and clustering to mapped road-accident severity and positive `TOTAL`. | An unavailable outcome cannot be treated as non-severe. Using the same subset keeps the two analyses comparable. Excluding missing severity can introduce selection bias. |
| G04, A4; C3 | Analyze severe/fatal together, and fatal alone in an additional rule-mining pass. | Combining heavy injury and fatal improves the event count for rare-outcome pattern discovery. A separate fatal target checks whether patterns differ for the most serious recorded category. Fatal case counts are not counts of deaths. |
| G05, Q6, Q12; latest E | Preserve every source row and its frequency during cleaning. Inspect exact duplicates rather than automatically removing them. | This retains the published granularity and an audit trail. An apparently repeated aggregate is not automatically an erroneous duplicate. The checked snapshot has no exact repeated rows after normalization. |
| G06, all interpretation | Describe associations with severity conditional on a recorded accident. | The dataset lacks traffic volume, distance driven, and driver-population exposure. The analysis cannot estimate accident incidence, individual driving risk, or causal effects. Nationality and location associations require especially cautious interpretation. |
| G07, C1, C3; A14 | Use seeds and snapshot-specific population assertions. | Seeds assist repetition; hardcoded checks of 908,064 cases and 3,083 severe/fatal cases detect population drift. A legitimate new snapshot requires a documented baseline update. Seeds do not guarantee identical results across library versions or changed experiment order. |

### Verified population definitions

| Population or outcome | Rows | Represented cases |
|---|---:|---:|
| Original dataset, preserved in the cleaned export | 1,000,500 | 1,211,799 |
| Known mapped road severity used for mining | 870,017 | 908,064 |
| Missing severity excluded from mining | 130,035 | 303,285 |
| Explicit non-traffic severity excluded from mining | 448 | 450 |
| Heavy injury or fatal within the mining population | 3,080 | 3,083 |
| Fatal within the mining population | 786 | 788 |

The known-severity baseline is `3,083 / 908,064 = 0.3395%`. Missing raw severity is `303,285 / 1,211,799 = 25.028%`. Neither denominator should be silently substituted for the other.

## 2. Cleaning and feature engineering

| ID and location | Implemented decision | Data-science rationale and limitation |
|---|---|---|
| D01, Q3–4 | Load raw fields as strings, trim whitespace, uppercase column names, and normalize header aliases. | This avoids premature loss of identifier formatting and gives downstream code a stable schema. Header normalization does not imply that all category values have been standardized or verified. |
| D02, Q4 | Convert empty strings to missing values. Keep missing fields missing. | Literal blanks must participate in coverage checks. Mode imputation would invent conditions the source did not record, especially when missingness differs by severity. |
| D03, Q6 | Require `TOTAL` to be positive, non-missing, and integral, then store it as `int64`. | Frequency expansion and weighted counts require valid multiplicities. Failing explicitly is preferable to silently rounding or discarding invalid weights. |
| D04, Q8, Q12 | Parse numeric fields with coercion and retain integral values as nullable `Int64`. | Coercion exposes unparseable values; nullable integers represent unavailable codes without forcing a fictitious zero. Zone and street remain identifiers, not numerical distances. |
| D05, Q12 | Keep `CITY` as zero-padded text; mark `000` and `999` unavailable. | Leading zeros carry identifier meaning. The earlier provenance log associates `999` with missing zones and treats it as a placeholder. This is an explicit cleaning policy, not a universal fact about every future export. |
| D06, Q12 | Keep only positive zone/street codes and nonnegative death counts. Retain positive street codes such as `999` and `9999`. | Nonpositive location codes are treated as unrecorded. Positive unusual codes remain because their meaning has not been established; deleting them would introduce an unsupported assumption. Zero deaths remains a valid reported value. |
| D07, Q12 | Add a unique 1-based `SOURCE_ROW`. | This traces a cleaned record back to its input position. It is not an individual incident identifier; a row may represent several cases. The corresponding workbook row is `SOURCE_ROW + 1`. |
| D08, Q14 | Parse source hours using `%I%p` and convert midnight/noon correctly. | A consistent 0–23 representation supports time grouping. Treating `12AM` as noon would materially change overnight patterns. The source does not provide a full incident date. |
| D09, Q14 | Use four equal six-hour periods with left-closed intervals. | Equal-width groups simplify categorical transactions and avoid overlapping endpoints. The bins summarize broad periods; they are not source-verified rush-hour definitions. Boundary sensitivity is checked later. |
| D10, Q16 | Treat birth years 0 and 1 as placeholders; estimate age as accident year minus birth year; accept ages 0–110. | This removes obvious year placeholders while preserving plausible recorded values. Year-only age may exceed the true age on the accident date by one year. The upper limit is a plausibility rule, not an estimate from a fitted distribution. |
| D11, Q16 | Use age bands 0–17, 18–24, ten-year adult bands through 55–64, and 65+. | Grouping reduces cardinality and improves rule readability. Separating under-18 and early-adult records permits distinct patterns. Do not assume that every person in the source perpetrator field was driving; very young ages need domain checking. |
| D12, Q18 | Preserve source severity and map four traffic labels to a consistent categorical target. | Keeping both raw and derived fields makes the mapping auditable. The data supplies labels, not clinical criteria for light versus heavy injury. |
| D13, Q18 | Add `SEVERITY_STATUS` and a nullable `IS_SEVERE_OR_FATAL`. | `ROAD_SEVERITY_RECORDED`, `MISSING`, `NON_TRAFFIC`, and a future `UNMAPPED` state distinguish why an outcome is unavailable. Unknown outcomes remain null rather than false. |
| D14, Q9–10; A3 | Audit `DEATH_COUNT`, coverage, and accident reason; exclude death count and accident reason from the mining feature list. | Outcome-derived information can produce tautological rules. The earlier cleaning log found the reason `DEATH` aligned with death-injury labels. These fields can support auditing without being used as contextual explanations. |
| D15, Q8, Q10 | Report missingness using both row counts and weighted case counts, including coverage among severe cases. | Aggregate weights mean row coverage can differ markedly from case coverage. Outcome-dependent recording can create apparent associations. Missingness comparisons identify a problem; they do not repair it. |
| D16, Q20 | Assert preserved rows, unique source indices, unchanged `TOTAL`, valid ages/hours, and consistent derived-field missingness. | These checks detect accidental data loss, weighting changes, and feature-boundary errors before downstream analysis. They do not validate undocumented category meanings or prove that source records are correct. |
| D17, Q20; latest E export | Export one `accidents_cleaned.csv` inside `accidents_cleaned.zip`. | The ZIP gives a compressed, portable handoff that pandas and both later notebooks can read. It contains the full cleaned population, not only mining-eligible cases. CSV loses nullable/category dtype metadata, so identifier dtypes must be specified when reloading. |

### Exact feature mappings

| Source severity | `SEVERITY_4_LEVEL` | Severe/fatal target |
|---|---|---|
| `SIMPLE` | `SIMPLE` | False |
| `LIGHT INJURY` | `LIGHT_INJURY` | False |
| `HEAVY INJURY` | `HEAVY_INJURY` | True |
| `DEATH INJURY` | `FATAL` | True |
| Missing, unmapped, or explicitly non-traffic | Missing | Missing |

| Time group | Local hour interval |
|---|---|
| Overnight | 00:00–05:59 |
| Morning | 06:00–11:59 |
| Afternoon | 12:00–17:59 |
| Evening | 18:00–23:59 |

Time bins use edges `[0, 6, 12, 18, 24]` with `right=False`. Age bins use `[0, 18, 25, 35, 45, 55, 65, 111]` with `right=False`, so age 110 remains eligible.

## 3. EDA added in the latest cleaning snapshot

These decisions refer to the 23 November code snapshot. Its four plotting blocks use all recorded years; no training-only filter is currently applied.

| ID | Implemented decision | Data-science rationale and limitation |
|---|---|---|
| E01 | Create `eda = clean.copy()` and add plotting helper fields to that copy. | This prevents EDA-specific fields from changing the downstream cleaned-data schema. Keep exporting `clean`, not `eda`. |
| E02 | Build `known` from mapped severity and compute weighted `SEVERE_CASES`. | Severity-rate denominators must exclude unknown outcomes. Assigning zero severe cases to unknown rows is harmless for bookkeeping only while the rate calculation still filters them out. |
| E03 | Plot weighted missing-case percentages by field and year. | This reveals changing recording coverage that a single whole-file missingness percentage would hide. Coverage patterns cannot establish their cause. |
| E04 | Plot annual severity composition as 100% stacked bars, keeping Unknown and Non-traffic separate. | Shares distinguish composition from total volume. Unknown is not a severity level and should remain visible. Rare heavy/fatal categories may be difficult to see, so exact counts are also needed. |
| E05 | Plot age-band by time-period severe/fatal percentages; hide cells with fewer than 100 known-severity cases and annotate group sizes. | Joint categories can expose patterns hidden by marginal charts. A minimum denominator improves readability but does not establish statistical precision, correct multiple comparisons, or validate the chosen bins. |
| E06 | Plot zone case volume against severe/fatal percentage, using zones with at least 1,000 known-severity cases, a log horizontal scale, an overall-rate line, and labels for the five highest shares. | High volume and high severe share are different findings. The denominator and log scale must be explicit. These five displayed labels are not the 12 anomaly flags from the separate peer-screening method. |
| E07 | Use `TOTAL` for chart aggregation and leave missing weather/road observations unfilled. | This keeps EDA consistent with the case-frequency analysis and avoids fabricating environmental evidence. More than 99% of raw represented cases lack weather, so weather-risk conclusions are unsupported. |

**Snapshot issues still open:** headings are shifted relative to their plotting blocks; the shared setup has a chart heading; the separately named road-type rate plot is absent; assertions appear after the plots; and the export success message is duplicated. The recommended order is validation, shared EDA setup, four correctly labelled chart cells, then export. Markdown narrative must remain in Markdown cells. These are documentation and integration corrections, not new modeling results.

## 4. Association rule mining

| ID and location | Implemented decision | Data-mining rationale and limitation |
|---|---|---|
| A01, A3, A5 | Encode eight categorical attributes as Boolean `FIELD=value` items. | One-hot encoding gives frequent-itemset algorithms interpretable transaction membership. Fields are road type, accident classification/nature, city, zone, time period, age band, and nationality group. With the current `get_dummies` call, missing values do not become a separate missing-category item. |
| A02, A5 | Expand encoded rows with `np.repeat` according to `TOTAL`. | This allows algorithms without a sample-weight argument to compute case-frequency support. It is frequency expansion, not synthetic minority oversampling. It raises memory use and does not establish that represented cases are statistically independent. |
| A03, A6, A14 | Use FP-Growth for main mining and Apriori as a comparison. | FP-Growth offers a different frequent-itemset search strategy; Apriori provides a meaningful alternative on the same transactions. The benchmark, not a blanket assumption, should support runtime claims. |
| A04, A6 | Use `min_support=0.0001`, `max_len=4`, and readable item names. | Low support accommodates rare severe outcomes, while limiting itemset size controls complexity. Four includes the target, so a target rule has at most three antecedent items. At 908,064 cases, joint support requires at least 91 cases, favoring broad patterns and excluding some rare ones. |
| A05, A7 | Generate only rules whose consequent is the selected severity target; sort antecedent items and rank rules by lift. | Targeted rules answer the project question. Canonical text supports matching across notebooks. Lift compares conditional severity with its baseline, but it is not a causal risk multiplier. |
| A06, A7 | Report joint support, confidence, lift, antecedent count, and target count. | These separate frequency, conditional severity, relative association, and sample size. A high lift without coverage can be operationally less important than a lower lift affecting more severe cases. |
| A07, A11 | Extract a context-only subset using road type, time, age, nationality, city, and zone; require at least 200 antecedent cases. | Excluding accident nature/classification from this subset separates contextual conditions from accident-type descriptions. The count filter reduces very small groups, but does not independently guarantee reliability. |
| A08, A12 | Run fatal-only FP-Growth at the same support and length, with antecedent count at least 100. | This checks whether fatal patterns differ from the combined target. The joint-support requirement still needs at least 91 fatal cases, about 11.5% of all 788 fatal cases, so the antecedent floor alone does not describe rarity selection. |
| A09, A8, A10 | Evaluate support thresholds `[0.0001, 0.0002, 0.0005, 0.001]` and confidence thresholds `[0, 0.01, 0.05, 0.10, 0.20, 0.50]`; the grid focuses on lift above 1. | This reveals how rule volume responds to thresholds. Filtering itemsets mined at the lowest support is sufficient for evaluating higher support thresholds on the same matrix. The final funnel does not impose one of these confidence thresholds. |
| A10, A14 | Benchmark 10k, 25k, 50k, 100k, and 200k transactions with seed 42, support 0.001, maximum itemset length 3, and Apriori `low_memory=True`. | Matched settings support a controlled comparison while limiting computational cost. These benchmark settings differ from main mining and should be labelled. Single timings and equal itemset counts do not establish universal speed or exact itemset equivalence. |
| A11, A16 | Apply one-sided Fisher exact tests and Benjamini–Hochberg correction; use `q < 0.01` in the final funnel. | This considers severe/fatal enrichment and multiplicity within the tested table. The tested family follows outcome-dependent candidate selection, so these q-values do not establish false-discovery control for the entire mining pipeline. The last-column lookup for target counts is also fragile. |
| A12, A15 | Check full-period rules with lift at least 1.5 year by year; skip a rule-year below 100 cases; calculate a 95% Wilson lower bound. | Year-specific baselines separate changing overall prevalence from association strength. Wilson bounds are more informative than a point rate alone for small event counts. Dividing by an estimated baseline is not a complete confidence interval for lift. |
| A13, A15 | Label Stable when all tested years have lift at least 1.5, minimum lower bound above 1, and maximum/minimum lift ratio at most 3; otherwise use Volatile or Unstable. | This combines persistence with bounded variation. The current function does not require all six years to have been tested, so the label must not automatically mean stable in every source year. Other candidates receive Not tested. |
| A14, A17 | Require a multi-item rule to improve on its best proper sub-rule by at least 1.2 times; single-item rules serve as baselines. | This removes combinations that add little beyond an already informative component. The 20% threshold is an analyst choice and is not a significance test. |
| A15, A20 | Apply the funnel cumulatively and report each rule's share of all severe cases. | A visible funnel makes selection auditable. Severe-case coverage links interestingness to practical reach. The saved 11 survivors are full-period descriptive survivors, not independently validated discoveries. |
| A16, A23–25 | Compare 2020–2022 with 2023–2025 using period-specific lift, minimum 100 antecedent cases, a lift-1.5 retention criterion, Spearman ranking, and test/train ratios. Add a training-year-only stability label in A25. | Ordered periods are more informative than a random split for temporal drift. However, candidates were mined using all years before this comparison. A25 improves label separation but does not repair candidate leakage. Call the current result a retrospective temporal comparison. |
| A17, A9, A18–19 | Examine recording status and the classifications within the 0–17 age group. | These checks question whether a strong rule reflects data collection or field meaning. They support cautious interpretation rather than a behavioral explanation about young drivers. |
| A18, A20–23 | Save core tables and figures, with an additional `outputs` dictionary. | Exported evidence supports reporting and cross-notebook handoffs. The dictionary is not an export loop; several listed CSVs are not actually written in the supplied code. README distinguishes real exports from intended exports. |

## 5. Additional rule robustness checks

The clustering notebook calls V1–V4 “independent validation.” They are supplementary checks on the same underlying dataset. Independence of a contributor or method does not create an independent statistical dataset.

| ID and location | Implemented decision | Data-science rationale and limitation |
|---|---|---|
| R01, C5 | Read the association notebook's 141-rule handoff and cache Boolean item masks. | Reusing exact canonical rule definitions prevents silent changes in what is being checked. Cached masks avoid repeating expensive comparisons across the same cases. |
| R02, C7 | Use 1,000 within-year label permutations, expanded case frequencies, sparse rule matrices, and a min-p adjustment labelled Westfall–Young in the notebook. | Within-year shuffling retains yearly target prevalence while breaking within-year links to the fixed rules. Sparse representation improves feasibility. The empirical floor is about `1/1001 = 0.001`. Holding selected rules fixed does not account for their earlier outcome-dependent selection or establish pipeline-wide family-wise error control. |
| R03, C10 | Recompute each stable rule's lift within recorded-road-type and missing-road-type strata; compare with 1.5. | Stratum-specific baselines test sensitivity to uneven recording. `ROAD_TYPE=EXTERNAL` cannot match the missing stratum and is Not applicable. The existing output counts it as a failed comparison. Both-stratum persistence does not prove missingness is harmless. |
| R04, C13 | Compare hour 0 with hours 1–5 by year, and recalculate overnight lifts with hour 0 removed. | This tests whether the aggregate overnight finding depends on one timestamp value. It cannot verify that midnight is a default or identify the cause of time-pattern changes. |
| R05, C16 | Vary time and age boundaries and split the 0–17 group into 0–12, 13–14 and 15–17; use a 100-case overall display threshold. | Nearby definitions reveal fragile boundary choices and heterogeneous broad groups. Alternative age bands are 18–24, 17–23, 19–25, 20–26 and 16–22. Evening variants are 18–23, 17–22, 19–23, 18–21 and 20–23. Overnight variants are 0–5, 1–5, 0–4 and 22–5. Testing many variants is exploratory and should not become post-hoc confirmation. |

## 6. Zone clustering

| ID and location | Implemented decision | Data-science rationale and limitation |
|---|---|---|
| Z01, C19 | Use one observation per zone, with `TOTAL`-weighted category shares for time, age, nationality, road type, and accident classification. | Profiles compare the mix of recorded accidents rather than distances between numeric zone codes. Each field's shares use cases with that field recorded. The denominators differ across fields and zones. |
| Z02, C19 | Include only zones with at least 1,000 known-severity cases. | Small zone profiles are noisy. The checked snapshot has 91 zones in the mining data and 78 eligible zones. This threshold limits which places the zone analysis describes. |
| Z03, C19 | Remove category-share columns whose mean across eligible zones is below 0.01, retaining `log_cases`. | This reduces rare feature dimensions that can disproportionately affect standardized distances. The cutoff uses an unweighted mean across zone profiles, not overall case-frequency prevalence. |
| Z04, C19 | Add `log10` case volume to composition features. | Log volume reduces the scale of extreme count differences while retaining information about recording volume. The resulting clusters concern both composition and volume, not composition alone. |
| Z05, C19 | Median-fill unavailable profile entries and apply `StandardScaler`. | Median filling avoids dropping zones; standardization puts shares and log volume on comparable numerical scales. Imputation can hide recording gaps, and standardized Euclidean distance is an analyst choice for compositional data. |
| Z06, C20–21 | Compare Ward hierarchical clustering and K-Means for k from 2 through 8; K-Means uses `n_init=30` and seed 42. | Both methods are appropriate numerical baselines for standardized profiles. Repeated K-Means starts reduce dependence on one random initialization. Comparing methods tests how representation and algorithm affect the grouping. |
| Z07, C20 | Select the best Ward silhouette only among k values at least 3. | The code excludes k=2 to avoid a presumed overly broad split, but this is a restriction, not evidence that k=2 is wrong. The checked result chooses k=3, while k=2 has a higher silhouette. The decision needs explicit domain justification or revision. |
| Z08, C21 | Compare Ward/K-Means assignments with ARI and run 30 subsamples of 80% of stored rows using seeds 100–129. | ARI compares assignments without requiring matching cluster numbers. Subsampling assesses sensitivity. It samples rows rather than represented cases. Rebuilding, rescaling, and refitting combine several sources of variation, so the result is stability of that procedure. |
| Z09, C21 | Fill resampled missing profile entries with zero before a later median-fill call. | Zero can legitimately mean no observed category share, but unavailable profiles are different. This deviates from the original median filling and needs a consistent policy. |
| Z10, C22 | Describe clusters using extreme mean standardized features, weighted severe shares, Wilson intervals, and a chi-square comparison. | Descriptions make groups interpretable; outcome comparisons examine an outcome absent from cluster inputs. These same-data summaries and nominal tests do not establish causation or stability on new observations. |
| Z11, C23 | Use two-component PCA for the display, after clustering in the full standardized feature space. | PCA provides a compact picture without claiming that a two-dimensional projection preserves all distances. Explained-variance labels should accompany it. The plot is not the space used to fit the clusters. |
| Z12, C19 | Find the modal city per zone and inspect its purity. | This checks whether zone codes map cleanly to one city. Main-city labels are descriptive majority assignments; low purity prevents confidently treating them as verified geographic mappings. |

## 7. Categorical accident-profile clustering

| ID and location | Implemented decision | Data-science rationale and limitation |
|---|---|---|
| K01, C26 | Use k-modes on time period, age band, nationality group, road type, and accident classification; encode missing categories as `UNKNOWN`. | Modes and category mismatches suit categorical records. Here missingness is an explicit modeling category, unlike association encoding and zone-profile construction. A cluster may therefore describe recording practice. |
| K02, C25–26 | Leave city and zone out of k-modes. | This reduces high-cardinality geographic partitions and complements the separate zone analysis. It does not remove all location-related confounding from other features. |
| K03, C26 | Fit on 40,000 rows using probabilities proportional to `TOTAL`, without replacement. | This controls cost and gives higher-frequency rows more opportunity for selection. It is weighted row sampling, not a simple sample of 40,000 represented cases. The distinction can affect the fitted modes. |
| K04, C26 | Request Cao initialization, `n_init=2`, `max_iter=50`, `n_jobs=1`, and seed 42. | Cao offers deterministic initialization; the iteration and worker limits control computational cost and reproducibility. In kmodes 0.12.2, Cao reduces `n_init` to 1. The code therefore does not perform the two restarts described in its narrative. |
| K05, C26 | Fit k=2–8 and choose k from the greatest slowdown in cost reduction using second differences. | This operationalizes an elbow heuristic. An apparent elbow is not a significance test or proof of a natural number of clusters. The checked solution chooses three. |
| K06, C27 | Predict unique feature combinations once, map assignments back to every row, and evaluate all cases using `TOTAL`. | Identical categorical inputs receive the same assignment, so avoiding duplicate predictions improves efficiency. Full-data severity summaries are not limited to the fitting sample, but remain descriptive same-data evaluations. |
| K07, C27 | Report cluster modes, case shares, severe-case coverage, severe shares, Wilson intervals, lift, and chi-square comparison. | These distinguish a typical category combination, cluster size, and outcome relevance. A mode is not a description shared by every cluster member. Non-overlapping intervals alone do not prove a causal or independently replicated difference. |

## 8. Zone anomaly screening and reproducibility

| ID and location | Implemented decision | Data-science rationale and limitation |
|---|---|---|
| N01, C29–30 | Define an unusual zone by excess severe outcomes relative to other zones in its Ward cluster, using a leave-one-zone-out peer rate. | Peers provide a contextual baseline; excluding the target zone prevents its own outcomes from determining its expectation. The peer grouping and peer rate are estimated from the same data. This does not fully adjust for all accident-mix differences. |
| N02, C30 | Use one-sided binomial tail probabilities and BH-adjusted q-values for peer and overall baselines. | This screens for excess outcomes while accounting for the number of zone tests within each table. The estimated peer rate is treated as fixed, so model uncertainty and between-zone heterogeneity are not fully represented. |
| N03, C30 | Flag only when `q < 0.05`, observed/expected ratio at least 1.5, and severe count at least 10. | Combining multiplicity, effect size, and event count avoids relying only on a tiny p-value. The cutoffs are screening choices, not validated policy thresholds or labelled-anomaly accuracy. |
| N04, C30–32 | Compare flagged codes with association rules and propose manual follow-up. | Agreement is complementary evidence on the same data. There are no labelled anomalies and no documented completed geographic/manual validation in the supplied notebooks. A flag identifies a review candidate, not a confirmed dangerous location. |
| P01, C1 | Reuse `rng` from seed 42 across permutation and sampling experiments. | This makes one execution sequence repeatable. Changing the permutation count also changes the later k-modes sample. Separate generators per experiment are a recommended correction. |
| P02, C1 | Suppress warnings globally. | This makes notebook output shorter but can hide convergence, compatibility, and deprecation issues. Visible warnings during final verification are preferable to blanket suppression. |
| P03, A22; C7–34 | Save plots at 300 DPI for association analysis and 200 DPI for most Part 3 figures; collect Part 3 summary values in one CSV. | Consistent evidence exports reduce transcription errors in the report and slides. Colours, label shortening, and selected annotations aid reading but do not change statistical evidence. The latest cleaning EDA currently displays plots without saving named PNG files. |

## 9. Open decisions and corrections

These items remain recommendations. Documenting them does not change the notebooks or validate their existing results.

| Priority | Correction | Why it matters |
|---|---|---|
| High | Split years before mining; freeze candidates and tuning decisions on 2020–2022 before testing on 2023–2025. | Removes the current outcome-dependent leakage from the candidate set. Full-period exploratory EDA must not be used to tune a claimed untouched evaluation. |
| High | Present Fisher/BH and fixed-candidate permutation outputs as exploratory checks. | Their tested families follow earlier selection on the same outcomes. Do not claim that the entire search process has ruled out chance. |
| High | Justify k=3 against k=2 and examine whether anomaly flags change with reasonable alternative k values. | The highest silhouette over all tested values is at k=2. Peer-screening expectations depend on the chosen clusters. |
| Medium | Sample represented case positions for k-modes if the intended design is case sampling; label row subsampling honestly. | Weighted sampling without replacement over aggregate rows is a different design. |
| Medium | Require complete intended year coverage for the strongest stability label, or report `Years_Tested` explicitly. | Skipping sparse years can otherwise overstate temporal persistence. |
| Medium | Mark the external-road V2 comparison Not applicable and implement any stated minimum stratum count. | Current output reports 10/11, although the meaningful comparison is 10/10 eligible stable rules. The function only excludes zero-case strata, not every stratum below 100. |
| Medium | Correct the Cao restart explanation, use separate RNGs, and align profile imputation across original fits and subsamples. | These make claimed methods match execution and improve reproducibility. |
| Medium | Finish the latest cleaning notebook integration, correct EDA headings, and remove the duplicate success message. | The pasted code is not a ready-to-run `.py` file; no road-type plotting block is present. Validation should precede the new plots, with export last. |
| Medium | Replace positional target-count access, compare itemset identities/supports, and implement intended CSV exports. | Column order, equal counts, and dictionaries alone are insufficient validation or output handling. |
| Ongoing | Confirm dataset coverage, geographic labels, field meanings, and missingness mechanisms; obtain exposure data for incidence questions. | The current observations cannot establish a recording change, driver roles, causal risk factors, or national accident rates. |

## 10. Parameter changes to discuss in the oral examination

- Raising minimum support generally removes rarer itemsets; a high-lift but low-count rule can disappear.
- Raising a confidence threshold can discard meaningful rare-outcome rules because the baseline is only about 0.34%.
- Increasing maximum itemset length expands the search and can reduce interpretability while increasing runtime and multiplicity.
- More permutations improve p-value resolution but do not repair candidate-selection bias.
- Changing age/time boundaries can alter support and lift; this is why the sensitivity checks matter.
- Increasing the minimum zone count excludes smaller zones and changes the population described by clustering.
- Removing `log_cases` changes the cluster question from composition plus volume toward composition alone.
- Different k values change peer membership and anomaly expectations. Flags should be checked for sensitivity.
- Replacing unknown categories by the mode can reduce missingness-driven clusters while inventing source values; it is not a neutral repair.

## Sources and provenance

The original cleaning provenance log identifies the Ministry of Interior Accident dataset and records a comparison between the official CSV and the supplied workbook. The workbook SHA-256 was checked again for this documentation and matches that log:

`e05295192da5b8097f649ec2118e9b6a11dbbcdfe89d96f89625d5dd95c157b4`

- [Official Accident dataset](https://www.data.gov.qa/explore/dataset/accident/information/) — dataset identifier `accident`; viewed 23 November 2026 for source description.
- [Official CSV export](https://www.data.gov.qa/api/explore/v2.1/catalog/datasets/accident/exports/csv) — a live export may differ from the analyzed snapshot.
- Original `DECISIONS.md`, checked 16 November 2026, for detailed source/cleaning provenance.
- The three notebook versions and the latest cleaning/EDA snapshot listed above.
- `Qatar_Accidents_Code_Consistency_Review.md`, prior execution records, and recalculated EDA summaries for result checks and open issues.

For dependencies and execution order, see [README.md](README.md) and [requirement.txt](requirement.txt).
