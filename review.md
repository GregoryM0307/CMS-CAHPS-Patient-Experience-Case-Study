# Detailed Code Review: CMS CAHPS Patient Experience Case Study

**Reviewed file:** `CMS_CAHPS_Complete_Case_Study.qmd` (261 lines)  
**Repository:** `GregoryM0307/CMS-CAHPS-Patient-Experience-Case-Study`  
**Review scope:** Completeness, reproducibility, analytical/statistical methodology, visualizations, and R/Quarto code quality.

---

## Summary

This repository lays out a clean, well-structured Quarto skeleton for analyzing CMS Doctors & Clinicians Quality Payment Program (QPP) CAHPS patient experience data. The narrative flow, HTML presentation defaults, use of modern tidyverse idioms, missing-data audit, and interactive `plotly`/`DT` elements are all strong foundations.

However, the case study is currently **not reproducible** (the dataset is missing and uses a local duplicate-download filename), **incomplete** (placeholder narrative with no empirical numbers, missing `README.md`, unused packages, unfulfilled variation objective), and contains **several statistical and visualization bugs** (a `weighted.mean()` `NA`-weight bug that corrupts the Bottom 20 table, double-counting patients across measures, apples-to-oranges gap benchmarking across unweighted/weighted estimators and heterogeneous measures, and an unreadable full-dataset bar chart).

---

## 1. What's Good (Strengths)

1. **End-to-end analytics narrative (lines 16–261):** Follows a clear CRISP-DM / case-study arc: Executive Summary → Business Understanding → Setup → Data Import → Data Understanding → Data Quality Assessment → EDA → Measure Benchmarking → Facility Benchmarking → Gap Analysis → Interactive Dashboard Elements → Findings → Recommendations → Limitations → Conclusion.
2. **Executive-friendly Quarto HTML configuration (lines 5–10):** `toc: true`, `toc-depth: 3`, `code-fold: true`, and `theme: cosmo` are great defaults for a stakeholder-facing HTML report.
3. **Modern R / tidyverse style:** Uses the native pipe (`|>`), `janitor::clean_names()` for snake_case column normalization, explicit `.groups = "drop"` in `summarise()`, and `reorder()` for sorted bar charts.
4. **Dedicated Data Quality Assessment section (lines 67–79):** Proactively auditing missingness with `naniar::miss_var_summary()` and `naniar::gg_miss_var()` before benchmarking is good practice.
5. **Right instinct on volume weighting (lines 140–153):** Recognizing that unweighted facility means can be distorted by patient volume and reaching for `weighted.mean()` demonstrates solid domain intuition.
6. **Interactive decision-support outputs (lines 191–237):** Including `plotly::ggplotly()` and an exportable `DT::datatable()` (`copy`, `csv`, `excel`) aligns directly with the stated decision-support objective.
7. **Candid Limitations section (lines 253–257):** Explicitly noting suppressed values, cross-sectional causality limits, and missingness shows good analytical awareness.

---

## 2. Completeness & Reproducibility Gaps

### 2.1 Missing Dataset & Non-Reproducible Local Filename (lines 45–48)
```r
cms_patient_care <- read_csv(
  "grp_public_reporting_cahps (1).csv"
) |>
  clean_names()
```
- The CSV `"grp_public_reporting_cahps (1).csv"` is not committed to the repository, and `(1)` is a browser duplicate-download artifact.
- There is no `data/` directory, download script, CMS Data.gov / Provider Data Catalog URL, or release year/quarter metadata. Anyone cloning the repo cannot render the document.
- **Recommendation:** Store the data path in a clean relative path (e.g., `data/grp_public_reporting_cahps.csv`), add a short download script or exact CMS Provider Data Catalog instructions in `README.md`, and verify the file exists with a clear error message if missing.

### 2.2 Missing Repository Scaffolding & Rendered Output
- The repository contains only `CMS_CAHPS_Complete_Case_Study.qmd`:
  - No `README.md` (project overview, data source, prerequisites, how to render).
  - No `renv.lock` (or session/package version documentation) for R environment reproducibility.
  - No `.gitignore` (to keep local `.Rhistory`, `.Rproj.user`, cache, etc. out of git).
  - No rendered `.html` output (or GitHub Pages deployment) confirming that the `.qmd` actually executes without errors.

### 2.3 Placeholder Narrative Without Empirical Numbers (lines 16–18, 239–261)
- **Executive Summary** (lines 16–18), **Findings** (lines 239–244), and **Recommendations** (lines 246–251) contain generic statements with zero concrete numbers, named CAHPS measures, named top/bottom organizations, or quantified benchmark gaps.
- **Recommendation:** Populate key figures using Quarto inline R expressions (e.g., `` `r nrow(cms_patient_care)` ``, `` `r scales::percent(national_avg / 100, accuracy = 0.1)` ``) and synthesize specific takeaways from the actual rendered results.

### 2.4 Unused Packages Loaded in Setup (lines 37–38)
- `library(knitr)` and `library(scales)` are loaded in Setup but never referenced anywhere in the document.
- **Recommendation:** Either use them—`knitr::kable()` for clean static tables and `scales::comma()` / `scales::percent()` for plot axes—or remove unused imports.

### 2.5 Unfulfilled Objective: Performance Variation Across Measures (line 27 vs. lines 111–124)
- Business Understanding states: *"Evaluate performance variation across CAHPS measures."*
- `measure_benchmark` only computes `average_score`, `median_score`, and `facilities = n()`. No dispersion metrics (`sd`, `iqr`, `min`, `max`, `p25`, `p75`) and no distribution visualization by measure (e.g., boxplot or violin plot) are included.

---

## 3. Analytical & Statistical Flaws

### 3.1 `weighted.mean()` Silently Produces `NA` on Missing Weights & Breaks Bottom 20 (lines 140–166)
```r
facility_scores <- cms_patient_care |>
  filter(!is.na(prf_rate)) |>
  group_by(facility_name) |>
  summarise(
    weighted_score = weighted.mean(prf_rate, patient_count, na.rm = TRUE),
    ...
  ) |>
  arrange(desc(weighted_score))

tail(facility_scores, 20)
```
- **Bug:** In base R, `weighted.mean(x, w, na.rm = TRUE)` removes `NA`s in `x`, **not** in `w`. If any row for a facility has `!is.na(prf_rate)` and `is.na(patient_count)`, `weighted.mean()` returns `NA` (and if all weights are `0`, it returns `NaN`).
- **Downstream impact:** `arrange(desc(weighted_score))` places `NA` values at the end of the tibble, so `tail(facility_scores, 20)` displays `NA` rows instead of the lowest-scoring facilities.
- **Fix:**
```r
facility_scores <- cms_patient_care |>
  filter(!is.na(prf_rate), !is.na(patient_count), patient_count > 0) |>
  ...

# Bottom 20 (explicitly excludes NA)
facility_scores |>
  slice_min(weighted_score, n = 20, with_ties = FALSE)
```

### 3.2 Apples-to-Apples Violation & Measure-Mix Confounding in Gap Analysis (lines 140–153, 171–179)
- `facility_scores$weighted_score` is a **patient-weighted** mean, while `national_average` is an **unweighted** row-level mean (`mean(cms_patient_care$prf_rate, na.rm = TRUE)`). Subtracting an unweighted benchmark from a weighted score mixes two incompatible estimators.
- Both metrics pool across **heterogeneous CAHPS measures** that have very different national baselines. A facility reporting only 2 high-scoring measures will look artificially better than a facility reporting 8 measures that include lower-scoring domains.
- **Fix:** Benchmark each facility **within each measure** first, then aggregate measure-level gaps:
```r
measure_avgs <- cms_patient_care |>
  filter(!is.na(prf_rate), !is.na(patient_count), patient_count > 0) |>
  group_by(measure_title) |>
  summarise(
    measure_national_avg = weighted.mean(prf_rate, patient_count),
    .groups = "drop"
  )

gap_analysis <- cms_patient_care |>
  filter(!is.na(prf_rate), !is.na(patient_count), patient_count > 0) |>
  left_join(measure_avgs, by = "measure_title") |>
  mutate(measure_gap = prf_rate - measure_national_avg) |>
  group_by(org_pac_id, facility_name) |>
  summarise(
    avg_benchmark_gap = weighted.mean(measure_gap, patient_count),
    measures_reported = n_distinct(measure_title),
    max_patient_count = max(patient_count),
    .groups = "drop"
  )
```

### 3.3 Double-Counting Patients in `total_patients` (line 149)
- `total_patients = sum(patient_count, na.rm = TRUE)` sums the measure-level survey denominator across every measure reported by a facility.
- Because the same surveyed patients respond to multiple CAHPS measures, summing across rows inflates `total_patients` by up to `measures_reported`x.
- **Fix:** Report `max_patient_count = max(patient_count)` or `median_patient_count = median(patient_count)` per measure (or label the sum explicitly as `total_measure_responses`).

### 3.4 Grouping by `facility_name` Instead of Unique Organization ID & Schema Risk (line 142)
- In CMS Doctors & Clinicians QPP CAHPS datasets, `org_pac_id` is the unique organization identifier. Grouping solely by `facility_name` can silently merge unrelated clinics/groups in different states that share a name.
- Additionally, CMS QPP group CAHPS CSVs commonly name the organization column `org_nm` (or `facility_name` depending on release). Without the dataset or a schema check, `group_by(facility_name)` may fail immediately at runtime.
- **Fix:** Group by `org_pac_id` alongside the organization name (`group_by(org_pac_id, org_nm)`), and validate required columns immediately after `read_csv()`.

### 3.5 No Minimum Volume or Measure-Count Thresholds for Rankings (lines 140–166)
- Organizations with very small `patient_count` or only 1–2 reported measures have high sampling variance and can dominate both Top 20 and Bottom 20 rankings.
- **Fix:** Enforce and document minimum eligibility criteria (e.g., `measures_reported >= 5` and a minimum `patient_count` threshold) before ranking top/bottom facilities.

### 3.6 No Handling of CMS Suppression / Footnote Columns or Type Parsing (lines 45–48, 255)
- The Limitations section notes suppressed values, yet the code never inspects footnote columns (`fn` / `footnote`) or verifies that `prf_rate` and `patient_count` parsed as numeric. If suppressed cells contain strings like `"Not Available"` or `"*"`, `read_csv()` parses the column as `character`, causing downstream numeric operations to fail.
- **Fix:** Pass `na = c("", "NA", "N/A", "Not Available", "*")` to `read_csv()` and explicitly inspect/summarize any footnote codes in Data Quality Assessment.

---

## 4. Visualization & UX Flaws

1. **Unreadable Gap Analysis bar chart (lines 183–189):**
   - Plotting every facility in `gap_analysis` with `geom_col() + coord_flip()` attempts to draw hundreds or thousands of bars on one chart, making y-axis labels completely illegible.
   - **Fix:** Show a diverging bar chart of the top 15 and bottom 15 facilities (colored by positive vs. negative gap with `geom_hline(yintercept = 0)`), plus a separate histogram/density plot of the full gap distribution.
2. **Missing titles, subtitles, axis labels, and themes across all 6 plots (lines 86–106, 129–135, 183–189, 196–206, 226–236):**
   - None of the plots include `labs(title = ..., subtitle = ..., x = ..., y = ..., caption = ...)` or a clean theme (e.g., `theme_minimal()`).
   - Expressions like `reorder(measure_title, average_score)` and `reorder(facility_name, benchmark_gap)` render literally as axis labels.
   - Long CAHPS `measure_title` labels are not wrapped (`stringr::str_wrap(measure_title, 40)`), compressing the plotting area.
3. **Duplicate chart (lines 129–135 vs. lines 196–206):**
   - Interactive Measure Benchmarking (`p`) is a verbatim duplicate of the earlier static Benchmark Visualization without added tooltips or new information. Keep one polished interactive version or differentiate their purposes.
4. **Overplotted scatterplot & raw Plotly tooltips (lines 226–236):**
   - `geom_point(size = 3)` without `alpha` (e.g., `alpha = 0.5`) and without a log x-axis (`scale_x_log10(labels = scales::comma)`) will heavily overplot on right-skewed patient volumes.
   - `aes(text = facility_name)` triggers an unknown aesthetic warning in `ggplot2` (silently hidden by `warning: false`), and `ggplotly(p2)` without `tooltip = "text"` renders raw variable names.
5. **Unformatted tables (lines 123, 159, 165, 212–220):**
   - `measure_benchmark`, `head()`, and `tail()` print raw console tibbles instead of `knitr::kable()` / `gt` tables.
   - `DT::datatable()` renders unrounded floating-point `weighted_score` values and raw snake_case column headers. Use `DT::formatRound()` and clean `colnames`.

---

## 5. Code Quality & Configuration Issues

1. **Global warning/message suppression hides bugs (lines 11–13):**
   - `execute: warning: false, message: false` silently hides `read_csv()` parsing problems, `NA` drops in `ggplot2`, and unknown aesthetic warnings. Scope suppression to specific chunks (such as `setup`) and fix underlying warnings.
2. **Inconsistent formatting and style:**
   - Indentation shifts from 2 spaces (lines 45–123) to 1 space (lines 129–237).
   - Quotes alternate between double (`"steelblue"`, `"drop"`) and single (`'steelblue'`, `'drop'`, `'darkorange'`).
   - Spacing around `=` and `+` is inconsistent (`na.rm=TRUE`, `measures_reported=n()`, `)+geom_point(size=3)`).
3. **Unnamed Quarto chunks & missing figure options:**
   - Adding `#| label: ...`, `#| fig-width`, `#| fig-height`, and `#| fig-alt` makes rendering easier to debug and improves HTML accessibility.

---

## 6. Prioritized Action Plan

1. **Fix reproducibility first:** Add `README.md`, clean up the CSV path (`data/grp_public_reporting_cahps.csv`), document the exact CMS dataset/year (or include a fetch script), and render the HTML output.
2. **Fix statistical bugs:** Filter `!is.na(patient_count)` and `patient_count > 0` before `weighted.mean()`, group by `org_pac_id` + org name, fix `total_patients` double-counting, and switch Gap Analysis to measure-level weighted benchmarks.
3. **Complete the variation & ranking analysis:** Add `sd`/`IQR` + a measure-level boxplot/violin plot, and apply minimum measure-count and volume thresholds to Top/Bottom 20 lists.
4. **Upgrade plots and tables:** Cap the gap chart to top/bottom N, add `labs()` + `theme_minimal()` + `str_wrap()` + `scales`, fix scatterplot overplotting/tooltips, remove the duplicate measure chart, and format tables with `knitr::kable()` and rounded `DT::datatable()`.
5. **Back the narrative with real numbers:** Replace template text in Executive Summary, Findings, and Recommendations with empirical results via inline R expressions.
