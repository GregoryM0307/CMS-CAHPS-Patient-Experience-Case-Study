# Code Review: CMS CAHPS Patient Experience Case Study

**Reviewed file:** `CMS_CAHPS_Complete_Case_Study.qmd`  
**Scope:** Completeness, reproducibility, analytical/statistical methodology, visualizations, and R/Quarto code quality.

---

## What's Good (Strengths)

- **Clear end-to-end case study structure:** The Quarto document follows a logical analytics narrative (Executive Summary → Business Understanding → Data Understanding → Data Quality → EDA → Measure & Facility Benchmarking → Gap Analysis → Interactive Dashboard → Findings, Recommendations, Limitations, Conclusion).
- **Strong Quarto HTML defaults (lines 5–10):** Enabling `toc: true`, `toc-depth: 3`, `code-fold: true`, and `theme: cosmo` sets up an executive-friendly deliverable where technical readers can expand code chunks on demand.
- **Modern R / tidyverse idioms:** Consistent use of the native pipe (`|>`), `janitor::clean_names()` for standardized column names, explicit `.groups = "drop"` in `summarise()`, and `reorder()` for sorted bar charts.
- **Proactive data quality assessment (lines 67–79):** Checking missingness with `naniar::miss_var_summary()` and `naniar::gg_miss_var()` before benchmarking is a strong habit.
- **Good domain intuition on volume weighting (lines 140–153):** Recognizing that facility scores should account for patient volume via `weighted.mean()` is the right instinct (though the implementation has edge cases noted below).
- **Interactive decision-support elements (lines 191–237):** Including `plotly::ggplotly()` and an exportable `DT::datatable()` (`copy`, `csv`, `excel`) directly supports the stated decision-support objective.
- **Honest limitations callout (lines 253–257):** Acknowledging CMS suppression, cross-sectional causality limits, and missing values shows solid analytical awareness.

---

## Completeness & Reproducibility Gaps

1. **Missing dataset and non-reproducible filename (lines 45–48):**
   - `read_csv("grp_public_reporting_cahps (1).csv")` references a local browser-duplicate download (`(1)`) that is not in the repository.
   - There is no `data/` directory, download script, CMS dataset URL, or documentation of which CMS QPP release year/quarter is required. Anyone cloning the repo cannot render the document.
2. **No `README.md`, environment specification, or rendered output:**
   - The repo contains only the raw `.qmd` file—no `README.md` explaining the project or how to run it, no `renv.lock` (or package version list), no `.gitignore`, and no rendered `.html` / GitHub Pages output verifying that the code executes cleanly.
3. **Generic, unquantified narrative sections (lines 16–18, 239–261):**
   - **Executive Summary**, **Findings**, and **Recommendations** contain template statements with zero actual numbers, measure names, facility names, or empirical evidence.
   - Using inline R expressions (e.g., `` `r round(national_average, 1)` ``) or summarizing concrete results from the rendered data would turn this from a skeleton into a completed case study.
4. **Unused packages loaded in Setup (lines 37–38):**
   - `knitr` and `scales` are loaded via `library()` but never called anywhere in the document (tables are printed as raw tibbles instead of `knitr::kable()`, and axis formatters like `scales::comma()` / `scales::percent()` are not used).
5. **Unfulfilled stated objective on measure variation (line 27 vs. lines 111–124):**
   - Business Understanding lists *"Evaluate performance variation across CAHPS measures"*, but `measure_benchmark` only computes `mean`, `median`, and `n()`—no dispersion metrics (`sd`, `IQR`, `min`, `max`) and no distribution plots by measure (e.g., boxplot/violin/ridgeline plot).

---

## Analytical & Statistical Flaws

1. **Apples-to-oranges comparison in Gap Analysis (lines 140–153, 171–179):**
   - `facility_scores` computes a **patient-weighted mean** (`weighted_score`), while `national_average` computes an **unweighted row-level mean** (`mean(cms_patient_care$prf_rate, na.rm = TRUE)`).
   - Comparing a weighted facility score against an unweighted national mean mixes incompatible estimators.
   - Even more importantly, both pool across **different CAHPS measures** that have different baselines. A facility reporting only two high-scoring measures will appear to outperform a facility reporting eight measures including harder ones (measure-mix confounding).
   - **Fix:** Benchmark each facility *within each measure* (`prf_rate - measure_weighted_avg`), then aggregate measure-level gaps (or standardize via measure-level z-scores) for facilities meeting a minimum measure-count threshold.
2. **`weighted.mean()` silently returns `NA` when `patient_count` is `NA` (lines 140–148):**
   - The pipeline filters `!is.na(prf_rate)` but does **not** filter `!is.na(patient_count)` or `patient_count > 0`.
   - In base R, `weighted.mean(x, w, na.rm = TRUE)` only drops `NA`s in `x`, **not** in `w`. Any facility with a missing `patient_count` on an otherwise valid `prf_rate` row will produce `weighted_score = NA` (and all-zero weights produce `NaN`).
   - **Downstream bug (line 165):** Because `arrange(desc(weighted_score))` places `NA`s at the bottom, `tail(facility_scores, 20)` will display `NA` rows instead of the lowest-scoring facilities!
   - **Fix:** Filter `filter(!is.na(prf_rate), !is.na(patient_count), patient_count > 0)` before summarizing, and use `slice_min(weighted_score, n = 20, with_ties = FALSE)` instead of `tail()`.
3. **Double-counting patients in `total_patients` (line 149):**
   - `total_patients = sum(patient_count, na.rm = TRUE)` sums survey denominators across all measures for a facility. Because the same surveyed patients contribute to multiple CAHPS measures, summing across rows inflates the patient count by up to the number of reported measures.
   - **Fix:** Report `max_patient_count` or `median_patient_count` per measure (or label it explicitly as `sum_of_measure_denominators`).
4. **No minimum volume or measure-count filter for Top/Bottom rankings (lines 140–166):**
   - Small facilities or organizations reporting only 1–2 measures have high sampling variance and can dominate the Top 20 and Bottom 20 lists.
   - **Fix:** Apply (and document) sensible minimum thresholds (e.g., `measures_reported >= 5` and minimum patient count) before ranking top/bottom performers.
5. **Grouping by `facility_name` instead of a unique organization ID (line 142):**
   - CMS Doctors & Clinicians QPP CAHPS files use `org_pac_id` (Organization PAC ID) as the unique group identifier; organization names (`facility_name` / `org_nm`) can collide across unrelated clinics or states, accidentally merging distinct entities.
   - Also note a **schema verification risk:** CMS QPP group CAHPS CSVs commonly use `org_nm` rather than `facility_name` depending on the release. Without the CSV or a schema assertion, column-name mismatches will fail at runtime.
6. **No handling of CMS suppression/footnote codes or parsing checks (lines 45–48, 255):**
   - Limitations mentions suppressed values, yet the code never checks footnote columns (e.g., `fn` / `footnote`) or verifies that `prf_rate` and `patient_count` parsed as numeric (if CMS encodes suppressed values as `"Not Available"` or `"*"`, `read_csv()` reads them as `character` and downstream numeric calls will fail).

---

## Visualization & UX Flaws

1. **Unreadable Gap Analysis bar chart (lines 183–189):**
   - Plotting every row of `gap_analysis` with `geom_col() + coord_flip()` will attempt to draw hundreds or thousands of horizontal bars on a single chart, making facility labels completely unreadable.
   - **Fix:** Plot a focused diverging bar chart of the top 15 and bottom 15 facilities (colored by positive vs. negative gap with `geom_hline(yintercept = 0)`), and pair it with a histogram/density plot of all benchmark gaps.
2. **Missing titles, subtitles, axis labels, and themes on all plots (lines 86–106, 129–135, 183–189, 196–206, 226–236):**
   - None of the 6 charts include `labs(title = ..., subtitle = ..., x = ..., y = ..., caption = ...)` or a clean theme (e.g., `theme_minimal()`).
   - Expressions like `reorder(measure_title, average_score)` and `reorder(facility_name, benchmark_gap)` appear verbatim as axis titles.
   - Long CAHPS `measure_title` labels are not wrapped (`stringr::str_wrap()`), which compresses the plot area.
3. **Duplicate chart (lines 129–135 vs. lines 196–206):**
   - The Interactive Measure Benchmarking plot is an identical copy of the earlier static Benchmark Visualization without added tooltips or insights. Keep one polished interactive version (or make the static and interactive charts serve distinct purposes).
4. **Overplotted scatterplot and raw Plotly tooltips (lines 226–236):**
   - `geom_point(size = 3)` with no `alpha` and no log scale on `patient_count` (`scale_x_log10(labels = scales::comma)`) will severely overplot on skewed patient volumes.
   - `aes(text = facility_name)` triggers an unknown aesthetic warning in `ggplot2` (hidden by `warning: false`), and `ggplotly(p2)` without `tooltip = "text"` displays raw snake_case variable names.
5. **Unformatted tables (lines 123, 159, 165, 212–220):**
   - `measure_benchmark`, `head()`, and `tail()` print raw console tibbles instead of formatted tables (`knitr::kable()` or `gt`).
   - `DT::datatable()` displays unrounded floating-point `weighted_score` values and raw snake_case column headers.

---

## Code Quality & Configuration Issues

1. **Global warning/message suppression masks real bugs (lines 11–13):**
   - Setting `warning: false` and `message: false` globally hides `read_csv()` parsing warnings, `NA` removals in `ggplot2`, and unknown aesthetic warnings. Prefer handling issues explicitly and scoping suppression to specific chunks (like package loading) only.
2. **Inconsistent formatting and style:**
   - Indentation shifts from 2 spaces (lines 45–123) to 1 space (lines 129–237).
   - Quotes alternate between double (`"steelblue"`, `"drop"`) and single (`'steelblue'`, `'drop'`, `'darkorange'`).
   - Inconsistent spacing around `=` and `+` (`na.rm=TRUE`, `measures_reported=n()`, `)+geom_point(size=3)`).
3. **Unnamed Quarto chunks & missing figure options:**
   - Adding chunk labels (`#| label: ...`) and figure dimensions/alt text (`#| fig-width`, `#| fig-height`, `#| fig-alt`) improves debugging, caching, and accessibility.

---

## Prioritized Recommendations

1. **Make the repo reproducible:** Add a `README.md`, document the exact CMS QPP CAHPS dataset source/year (or include a sample/download script), remove `(1)` from the CSV path, and render/commit or publish the HTML output.
2. **Fix the core statistical bugs:** Filter `!is.na(patient_count)` and `patient_count > 0` before `weighted.mean()`, group by `org_pac_id` + organization name, fix `total_patients` double-counting, and compute measure-level benchmark gaps instead of comparing weighted facility scores to an unweighted pooled mean.
3. **Add variation metrics & volume thresholds:** Include `sd`/`IQR` and a measure-level distribution plot to fulfill the variation objective, and enforce minimum measure/patient thresholds for Top/Bottom rankings.
4. **Polish visualizations and tables:** Cap the gap bar chart to top/bottom N, add `labs()` + `theme_minimal()` + `str_wrap()` + `scales`, fix scatterplot overplotting/tooltips, deduplicate the measure bar chart, and format tables with `knitr::kable()` / rounded `DT::datatable()` columns.
5. **Complete the narrative with real numbers:** Replace placeholder Executive Summary, Findings, and Recommendations with data-backed results using inline R expressions.
