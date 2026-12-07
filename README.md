# CodeAlpha Data Analytics Internship — Task 2: Exploratory Data Analysis (EDA)

## Project Overview
This project conducts a full Exploratory Data Analysis (EDA) on the e-commerce dataset (`books_dataset.csv`) collected in Task 1. It examines data types, missing/duplicate records, pricing anomalies, statistical hypothesis tests, and visual distributions.

## Questions Investigated
1. What is the distribution and spread of book prices?
2. How are star ratings distributed across the catalog?
3. **Hypothesis Test:** Do higher-rated books cost significantly more than lower-rated books?
4. Are there extreme price outliers?
5. What data quality issues need to be addressed before downstream modeling?

## Tech Stack
* **Python 3**
* **Pandas & NumPy** — Data profiling and descriptive statistics
* **SciPy** — Pearson correlation and One-Way ANOVA testing
* **Matplotlib & Seaborn** — Statistical visualizations

## Key Analytical Findings
* **Hypothesis Validation:** Pearson correlation and One-Way ANOVA ($p > 0.05$) show no statistically significant price difference across star ratings—book pricing is independent of customer rating.
* **Anomaly Detection:** IQR outlier analysis confirmed price boundaries and checked for extreme pricing anomalies.
* **Data Issues Flagged:** `Availability` contains a single constant value (`In stock`) across all rows (zero variance) and should be dropped prior to machine learning tasks.

## Visuals Included
* `1_price_distribution.png` — Histogram, KDE curve, and Boxplot of book prices.
* `2_rating_distribution.png` — Bar chart of book counts across 1–5 star ratings.
* `3_price_vs_rating.png` — Boxplot and stripplot comparing book prices across rating tiers.
