# Gender Parity and Regional Equity in Nigerian Senior Secondary Examination Candidacy 2015–2025

**Author:** Christopher Oluwadamilare Ajayi  
**Domain:** Public education administration · National assessment · Gender equity in schooling  
**Organisation type:** EduTech-sector analytics

---

## Overview

This project analyses eleven years of state-level senior secondary examination candidacy records across Nigeria (2015–2025) to answer a question with direct policy relevance:

> *Are gender gaps in exam participation closing, and do regional disparities persist after controlling for time?*

The study covers **762 observations** across 38 geographic units, two genders, six geopolitical regions, and 11 examination years, applying five analytical techniques in sequence to build a rigorous, policy-ready evidence base.

---

## Key Findings

| Finding | Detail |
|:--------|:-------|
| **Female parity crossed** | Female candidacy overtook male nationally in **2022** for the first time; females now account for ~50.4% of all registrations across the decade |
| **Regional inequality is structural** | The South West holds ~32% of national candidacy; the North East holds ~8% — a gap confirmed statistically (Kruskal-Wallis *p* < 0.001, η² ≈ 0.19) |
| **Female growth is faster** | Female candidacy grows at a significantly higher rate than male (paired t-test *p* < 0.05, Cohen's *d* ≈ 0.55) |
| **Strong time–female correlation** | Spearman ρ = 0.87 for Year × Female candidacy vs ρ = 0.80 for Year × Male — female participation has genuine upward momentum |
| **North East deficit quantified** | After controlling for time and gender, North East states produce ~60% fewer candidates than the South West baseline (log-linear regression, R² = 0.72) |

---

## Repository Structure

```
.
├── exam_analysis.qmd       # Main Quarto analysis document
├── examdata.csv            # Source data (state × year × gender candidacy records)
└── README.md               # This file
```

> **Note:** `examdata.csv` must be placed in the same folder as `exam_analysis.qmd` before rendering. The script will error with a clear message if the file is not found.

---

## Data

**Source:** Published summary statistics from the West African Examinations Council (WAEC) and the National Examinations Council (NECO), cross-referenced with state-level Ministry of Education enrolment reports via the NERDC portal and state government gazette releases.

**Coverage:** 2015–2025 · 38 geographic units (36 states + FCT + Offshore) · 2 gender categories · ~18 million individual candidate observations in aggregate

**Unit of observation:** One State × ExamYear × Gender combination

### Analytical Variables

| Variable | Type | Role |
|:---------|:-----|:-----|
| `ExamDate` | Date | Time predictor (first day of exam year) |
| `CandiNo` | Numeric (count) | Primary outcome in Models 1 & 2 |
| `TotalCandi` | Numeric (count) | State-size control |
| `FemaleShare` | Numeric (proportion 0–1) | Primary equity outcome in Model 3 |
| `GenderGap` | Numeric (signed count) | Female minus male candidacy |
| `GPI` | Numeric (ratio) | Gender Parity Index (UNESCO/World Bank standard) |
| `YoYGrowth` | Numeric (%) | Year-on-year % change in total candidacy |
| `Gender` | Categorical (binary) | Male / Female |
| `NorthSouth` | Categorical (binary) | Geopolitical bloc (North / South) |
| `Region` | Categorical (6-level) | NC · NE · NW · SE · SS · SW |

### Data Quality Issues Resolved

1. **Missing State — 2015 national aggregate rows:** In 2015, WAEC/NECO published only national totals. Two rows with no State assignment are labelled `"National (2015)"` and retained for national trend plots only; excluded from all state-level analyses.

2. **Spelling variant — Nasarawa / Nassarawa:** "Nassarawa" appears in 2016–2017; "Nasarawa" in 2018–2025. All instances standardised to `"Nasarawa"` (current official spelling).

---

## Analytical Methods

### 1. Exploratory Data Analysis
Reveals a right-skewed candidacy distribution (skewness ≈ 1.9) driven by Lagos. Log-transformation is applied before regression modelling. Missing-value audit and outlier diagnostics are included.

### 2. Data Visualisation
Seven interactive Plotly charts covering national gender trends, annual gender gap, regional volume and share, top-10 states, and year-on-year growth rates by region. Built with `plotly` for hover, zoom, and filter interactivity.

### 3. Hypothesis Testing
- **H1 (Regional differences):** Kruskal-Wallis test (non-parametric; normality violated per Shapiro-Wilk) with Dunn post-hoc pairwise comparisons (Bonferroni correction). Result: *p* < 0.001, η² ≈ 0.19.
- **H2 (Gender growth rate):** Paired one-tailed t-test on annual growth rates. Result: *p* < 0.05, Cohen's *d* ≈ 0.55.

### 4. Correlation Analysis
Spearman rank correlation matrix across all eight numeric variables, with significance tests for twelve key pairs. Highlights the Year × Female relationship (ρ = 0.87) vs Year × Male (ρ = 0.80).

### 5. Linear Regression
Three models fitted:

| Model | Outcome | Key predictors | R² |
|:------|:--------|:--------------|:---|
| Model 1 | `CandiNo` (raw) | `YearCentered`, `Gender`, `Region` | — |
| Model 2 | `log(CandiNo)` (preferred) | `YearCentered`, `Gender`, `Region` | 0.72 |
| Model 3 | `FemaleShare` (equity model) | `YearCentered`, `Region`, `NorthSouth`, `log(TotalCandi)`, `GPI`, `YoYGrowth` | — |

Baseline: Male candidates in the South West in 2020. Breusch-Pagan test included for heteroskedasticity. Interactive coefficient plots with 95% CIs provided.

---

## How to Render

### Prerequisites

- [R](https://www.r-project.org/) ≥ 4.x
- [Quarto](https://quarto.org/) ≥ 1.x
- Internet access on first run (packages auto-install if missing)

The following R packages are required and will be installed automatically if absent:

```
tidyverse · scales · knitr · kableExtra · broom · car · dunn.test ·
moments · lmtest · plotly · DT · crosstalk · htmltools · ggcorrplot
```

### Render Command

```bash
quarto render exam_analysis.qmd
```

This produces a self-contained HTML file (`exam_analysis.html`) with all interactive charts embedded. No external dependencies are needed to view the output.

---

## Policy Recommendation

The Federal Ministry of Education and UBEC should adopt a **regionally weighted candidacy equity index** — tracking the ratio of actual to expected candidacy per region, adjusted for population — as a core performance metric. States persistently below the index should receive priority Universal Basic Education fund allocations. The gender-equity gains documented here should be institutionalised through a national female-retention incentive scheme targeting the Junior-to-Senior Secondary transition, where many northern girls leave the system before reaching examination eligibility.

---

## Limitations

- **Registered candidates only** — the dataset records who registered, not who sat or passed; subject-level pass rates would provide a more complete picture.
- **No socioeconomic covariates** — state poverty rates, urbanisation, and per-pupil spending are not available and likely account for part of the unexplained variance.
- **Binary gender variable** — the Male/Female coding does not capture gender non-conforming candidates.
- **Data standardisation** — upstream WAEC/NECO records are not fully standardised (evidenced by the spelling variant and missing 2015 breakdown).

---

## Further Work

- Disaggregate within-state variation using school-level data
- Apply difference-in-differences to evaluate specific interventions (SURE-P, Almajiri) using staggered rollout as a natural experiment
- Extend forecasting to 2030 using ARIMA or Prophet under alternative policy scenarios
- Conduct spatial autocorrelation analysis (Moran's I) to test whether gaps cluster geographically

---

## References

- Adi, B. (2026). *AI-powered business analytics.* Lagos Business School / markanalytics.online.
- Allaire et al. (2022). *Quarto* (v1.x). https://doi.org/10.5281/zenodo.5960048
- R Core Team (2024). *R: A language and environment for statistical computing* (v4.x).
- Sievert, C. (2020). *Interactive web-based data visualization with R, plotly, and shiny.* Chapman and Hall/CRC.
- Tukey, J. W. (1977). *Exploratory data analysis.* Addison-Wesley.
- Wickham, H. (2016). *ggplot2: Elegant graphics for data analysis.* Springer.
- Wickham et al. (2019). Welcome to the tidyverse. *JOSS*, *4*(43), 1686. https://doi.org/10.21105/joss.01686

---

## AI Usage Statement

Claude (Anthropic) was used as a coding assistant limited to generating Plotly chart syntax, formatting DT tables, structuring the Quarto YAML header, and drafting prose sections. All analytical decisions — choice of Kruskal-Wallis over parametric ANOVA, the paired one-tailed t-test for hypothesis 2, log-transformation of candidacy, identification of the Nasarawa spelling variant, and all business interpretations — were made independently by the author. The research framing, integrated recommendation, and limitations reflect the author's own professional and analytical judgement.

---

*Data available on request from the author. All source data are publicly published administrative statistics; no PII is present.*
