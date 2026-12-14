# Biostatistics with R: Labs and Final Project

**Diana E. Dancea**

Coursework from STA 5195 Biostatistics (Spring 2025, taught by Dr. Zhijun Yin): nine R Markdown labs and a group final project. Each lab is a self-contained report that explains a statistical method, implements it in R, and interprets the output. Source files (`.Rmd`) and rendered reports (`.pdf`) are both included.

## Contents

- [Overview](#overview)
- [Labs](#labs)
- [Final project](#final-project)
- [Methods and tools](#methods-and-tools)
- [Repository structure](#repository-structure)
- [Reproducing the reports](#reproducing-the-reports)
- [Contact](#contact)

## Overview

The labs follow the standard arc of an applied biostatistics course: descriptive statistics and probability, then estimation and hypothesis testing, then modeling (ANOVA, regression, time series), and finally nonparametric alternatives. The final project applies the same methods to a 30,000-row sales dataset.

Every lab uses the same format:

1. A short review of the previous lab
2. A written introduction to the method, with its hypotheses and assumptions
3. Commented R code with a stated goal, inputs, and outputs
4. A visualization of the result
5. A written interpretation

## Labs

| # | Topic | Methods | Data | Files |
|---|-------|---------|------|-------|
| 1 | R basics and R Markdown | Functions, variable types, knitting documents | None | [Rmd](r-markdown-labs/BiostatsLab1.Rmd) · [PDF](pdfs-of-labs/BiostatsLab1New.pdf) |
| 2 | Descriptive statistics | Mean, median, standard deviation, range; histogram, boxplot, scatter plot | `aflsmall2.csv` (4,296 margin values by year) | [Rmd](r-markdown-labs/BiostatsLab2.Rmd) · [PDF](pdfs-of-labs/BioStatsLab2FINAL.pdf) |
| 3 | Probability and distributions | Simulated coin flips and dice rolls; binomial and normal sampling; density comparison | Simulated | [Rmd](r-markdown-labs/BiostatsLab3.Rmd) · [PDF](pdfs-of-labs/BiostatsLab3.pdf) |
| 4 | Confidence intervals | z and t intervals for a mean; two-sample interval for a difference in means; error-bar plots | Simulated, `iris` | [Rmd](r-markdown-labs/BiostatsLab4.Rmd) · [PDF](pdfs-of-labs/BiostatsLab4.pdf) |
| 5 | Hypothesis testing | One-sample and two-sample t-tests; null and alternative hypotheses; p-values | Simulated | [Rmd](r-markdown-labs/BiostatsLab5.Rmd) · [PDF](pdfs-of-labs/BiostatsLab5.pdf) |
| 6 | ANOVA and chi-square tests | One-way and two-way ANOVA with interaction; Tukey HSD; goodness of fit; test of independence | `mtcars`, example tables | [Rmd](r-markdown-labs/BiostatsLab6.Rmd) · [PDF](pdfs-of-labs/BiostatsLab6Dancea.pdf) |
| 7 | Regression analysis | Simple and multiple linear regression; diagnostic plots; Durbin-Watson, Breusch-Pagan, and Shapiro-Wilk tests | `mtcars` | [Rmd](r-markdown-labs/BiostatsLab7.Rmd) · [PDF](pdfs-of-labs/BiostatsLab7.pdf) |
| 8 | Time series analysis | Additive and multiplicative decomposition; ARIMA model selection; 12-month forecast | `AirPassengers` | [Rmd](r-markdown-labs/BiostatsLab8.Rmd) · [PDF](pdfs-of-labs/BiostatsLab8Dancea.pdf) |
| 9 | Nonparametric methods | Mann-Whitney U, Kruskal-Wallis, Wilcoxon signed-rank, Spearman rank correlation | Example data | [Rmd](r-markdown-labs/BiostatsLab9.Rmd) · [PDF](pdfs-of-labs/BiostatsLab9Dancea.pdf) |

### Selected results

- **Lab 6:** One-way ANOVA on `mtcars` found that fuel efficiency differs by cylinder count (F = 39.7, p < 0.001), and Tukey HSD showed all three pairwise differences were significant. In the two-way model, neither transmission type (p = 0.056) nor its interaction with cylinder count (p = 0.27) reached significance.
- **Lab 7:** Adding vehicle weight to a horsepower-only model of fuel efficiency raised adjusted R² from 0.59 to 0.81. Residual assumptions were checked with diagnostic plots and three formal tests.
- **Lab 8:** `auto.arima()` selected a seasonal ARIMA(2,1,1)(0,1,0)[12] model for monthly airline passengers, with a training MAPE of 2.8%.

## Final project

**An Analysis of Sales in Retail and Warehouse Data** · [Rmd](r-markdown-labs/BiostatsFinalReport.Rmd) · [PDF](pdfs-of-labs/BiostatsFinalReport.pdf)

A three-person group project (team name: The Miners) analyzing how product type and supply activity relate to retail sales. My contribution was the literature review, data collection, and data cleaning.

**Data:** [Retail sales data with seasonal trends and marketing](https://www.kaggle.com/datasets/abdullah0a/retail-sales-data-with-seasonal-trends-and-marketing) from Kaggle. The file has 30,000 records from 2020 covering supplier, item type, retail sales, retail transfers, and warehouse sales.

**Approach:** The report answers twelve questions grouped as descriptive, inferential, time-based, and predictive.

**Key findings:**

| Question | Method | Result |
|----------|--------|--------|
| Do beer and wine differ in mean retail sales? | Welch two-sample t-test | Beer 14.12 vs. wine 3.20; 95% CI for the difference 9.25 to 12.60; p < 0.001 |
| Do retail sales differ across the eight item types? | One-way ANOVA | F = 123.5, p < 0.001 |
| Do warehouse sales differ across item types? | One-way ANOVA | F = 212.8, p < 0.001 |
| Is item type associated with high or low sales? | Chi-square test of independence | χ² = 6058.8, df = 7, p < 0.001 |
| Are retail transfers related to retail sales? | Pearson correlation | r = 0.84 |
| Do warehouse sales predict retail sales? | Simple linear regression | R² = 0.24 |
| Can transfers, warehouse sales, and item type predict retail sales together? | Multiple linear regression | Adjusted R² = 0.72 |

**Limitations noted in the report:**

- The data covers a single year, so no year-over-year trend can be assessed.
- The chi-square test produced a small-expected-count warning, so that p-value should be read with caution.

**Proposed next steps:** time-series forecasting with additional years of data, cluster analysis to identify product segments, and machine learning models for prediction.

## Methods and tools

**Statistical methods**

- Descriptive statistics and exploratory data analysis
- Probability simulation; binomial and normal distributions
- Confidence intervals (one-sample and two-sample)
- Hypothesis testing: t-tests, one-way and two-way ANOVA, Tukey HSD, chi-square tests
- Correlation; simple and multiple linear regression; regression diagnostics
- Time series decomposition and ARIMA forecasting
- Nonparametric tests: Mann-Whitney U, Kruskal-Wallis, Wilcoxon signed-rank, Spearman correlation

**Software**

- R and RStudio
- R Markdown and knitr for reproducible reports
- Packages: `ggplot2`, `dplyr`, `tidyr`, `readr`, `car`, `lmtest`, `tsibble`, `forecast`

## Repository structure

```
.
├── README.md
├── r-markdown-labs/     # R Markdown source: Labs 1-9 and the final project
└── pdfs-of-labs/        # Rendered PDF reports: Labs 1-9 and the final project
```

## Reproducing the reports

1. Install [R](https://www.r-project.org/) and [RStudio](https://posit.co/download/rstudio-desktop/).
2. Install the packages:

   ```r
   install.packages(c("rmarkdown", "knitr", "ggplot2", "dplyr", "tidyr",
                      "readr", "car", "lmtest", "tsibble", "forecast"))
   ```

3. Open any `.Rmd` file in RStudio and click **Knit**.

Most labs use simulated data or datasets built into R (`iris`, `mtcars`, `AirPassengers`) and run as-is. Two reports read external files that are not stored in this repository and must be placed in the same folder first:

- **Lab 2:** `aflsmall2.csv`
- **Final project:** the Kaggle dataset linked above, saved as `retailAndWherehouseSale.csv`

Knitting to PDF also requires a LaTeX installation, for example `tinytex::install_tinytex()`.

## Contact

Diana E. Dancea · GitHub: [@DianaDancea](https://github.com/DianaDancea)
