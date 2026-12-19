# Plan: Evolution of Music — Interactive Statistical Analysis Dashboard

## 1. Project Overview

**Topic:** Evolution of Music — How musical characteristics, popularity, and style have changed across decades.
**Dataset:** `data_random_10000 (1).csv` — 10,000 Spotify tracks spanning approximately 1920–2020+.
**Goal:** Build a fully interactive statistical analysis dashboard that automatically analyses every feature in the dataset, generates suitable visualisations, and provides deep statistical insights about how music has evolved over time.

---

## 2. Dataset Description

| Column | Type | Description |
|---|---|---|
| `year` | int | Release year of the track |
| `release_date` | string | Full release date (YYYY-MM-DD or partial) |
| `name` | string | Track name |
| `artists` | string | Artist(s) stored as a Python-style list string |
| `id` | string | Spotify track ID |
| `popularity` | int | Spotify popularity score (0–100) |
| `duration_ms` | int | Track duration in milliseconds |
| `explicit` | int | Explicit content flag (0 = no, 1 = yes) |
| `acousticness` | float | Confidence measure of acoustic content (0.0–1.0) |
| `danceability` | float | How suitable a track is for dancing (0.0–1.0) |
| `energy` | float | Perceptual measure of intensity and activity (0.0–1.0) |
| `instrumentalness` | float | Predicts whether a track has no vocals (0.0–1.0) |
| `liveness` | float | Detects presence of a live audience (0.0–1.0) |
| `loudness` | float | Overall loudness in dB (typically –60 to 0) |
| `speechiness` | float | Presence of spoken words (0.0–1.0) |
| `tempo` | float | Estimated tempo in BPM |
| `valence` | float | Musical positiveness (0.0 = sad/angry, 1.0 = happy) |
| `key` | int | Estimated musical key (0–11 Pitch Class notation) |
| `mode` | int | Modality: 1 = major, 0 = minor |

**Feature Types:**
- **Numerical (continuous):** acousticness, danceability, duration_ms, energy, instrumentalness, liveness, loudness, speechiness, tempo, valence, popularity
- **Numerical (discrete/ordinal):** year, key, mode, explicit
- **Categorical (text):** artists, name, id, release_date

---

## 3. Research Questions

1. How have audio features (energy, danceability, valence, acousticness, loudness) changed decade by decade?
2. Has music become louder over time (Loudness War)?
3. How has track duration evolved — are songs getting shorter?
4. Has explicit content increased in modern music?
5. How has popularity distribution shifted across decades?
6. Which decades produce the most positive (high valence) vs. melancholic (low valence) music?
7. How has tempo (BPM) changed across the history of recorded music?
8. Has music become less acoustic and more electronic over time?
9. What is the distribution of major vs. minor key usage over time?
10. Are there significant correlations between audio features and popularity?

---

## 4. Dashboard Sections & Features

### Section 1 — Dataset Overview
- Dataset summary: row count, column count, feature types, missing values, duplicates
- Key statistics cards: total tracks, year range, most popular artist, average popularity
- Dataset preview table (first 10 rows, sortable and filterable)
- Feature type classification summary (numerical / categorical / temporal)

### Section 2 — Data Distribution (Per-Feature Visualisations)
For every numerical feature, automatically generate:
- Histogram (bin count slider)
- Box plot
- Violin plot
- Density (KDE) plot
- Q-Q plot for normality assessment
- Mean and median overlay toggles
- Normal distribution curve overlay
- Standard deviation bands (1σ, 2σ, 3σ)

For every categorical/discrete feature, automatically generate:
- Bar chart
- Count plot
- Pie / donut chart

For temporal features (year, release_date):
- Time-series line chart (tracks per year / decade)
- Monthly/yearly distribution
- Trend lines per audio feature over decades

### Section 3 — Descriptive Statistics
Expandable "View Statistical Analysis" dropdown for every feature:
- Count, Mean, Median, Mode, Min, Max, Range
- Standard deviation, Variance
- Q1, Q3, IQR
- Skewness, Kurtosis
- Missing values count and percentage
- Unique values count
- Distribution type assessment
- Normality assessment (Shapiro-Wilk)
- Outlier detection (IQR method)
- Percentage distribution
- Mean vs. median comparison narrative

### Section 4 — Correlation Analysis
- Pearson correlation matrix heatmap
- Spearman correlation matrix heatmap
- Top strong positive correlations (r > 0.5)
- Top strong negative correlations (r < −0.5)
- Correlation coefficients with p-values
- 95% confidence intervals for key correlations
- Bonferroni correction for multiple testing
- Plain-language relationship explanations for each significant pair

### Section 5 — Data Sampling
- Random sample explorer (adjustable sample size slider)
- Decade-based sampling comparisons
- Distribution comparison across sampled subgroups
- Bootstrap confidence intervals for means

### Section 6 — Inferential Statistics / Hypothesis Testing
Automated test selection based on data type and distribution:
- **Shapiro-Wilk:** normality test for each numerical feature
- **Independent t-test:** compare features between pre-1980 vs. post-1980 music
- **ANOVA:** compare mean features across decade groups
- **Chi-square:** test independence between categorical features (explicit × mode, key × mode)
- **Mann-Whitney U:** non-parametric alternative when normality is rejected
- **Kruskal-Wallis:** non-parametric ANOVA across decade groups

For every test, display:
1. Test name and why it was selected
2. Null hypothesis (H₀) and alternative hypothesis (H₁)
3. Test statistic and degrees of freedom
4. P-value and significance decision (α = 0.05)
5. Effect size (Cohen's d / η² / Cramér's V)
6. Plain-English interpretation

### Section 7 — Significance Testing Panel
- Side-by-side feature comparison tool (select any two features)
- Interactive p-value visualisation
- Effect size interpretation cards
- Multiple comparison corrections (Bonferroni, FDR/BH)

### Section 8 — Regression Analysis
- Simple linear regression for each numerical feature vs. year (trend over time)
- Multiple regression: popularity ~ all audio features
- Scatter plots with regression lines and confidence bands
- R², adjusted R², RMSE, F-statistic, p-value for each model
- Residuals analysis plots
- Feature importance ranking based on regression coefficients

### Section 9 — Insights & Conclusions
- Automatically generated narrative per feature trend
- Overall dataset report:
  - Most important trends discovered
  - Strongest correlations found
  - Key statistical test results
  - Evolution narrative (1920s → 2020s)
  - Limitations (dataset biases, Spotify popularity skew, sampling)

---

## 5. Interactive Controls

| Control | Location | Function |
|---|---|---|
| Column selector panel | Sidebar | Click any column to load its visualisation |
| Plot type switcher | Each feature card | Toggle between histogram / boxplot / violin / density / QQ |
| Histogram bin slider | Histogram view | Adjust bin count (5–100) |
| Mean/Median toggle | Each numerical plot | Overlay or hide mean and median lines |
| Normal curve overlay | Histogram/density | Toggle fitted normal distribution |
| SD bands toggle | Histogram/density | Show/hide 1σ, 2σ, 3σ bands |
| Feature comparison | Section 7 | Select two features to compare side by side |
| Decade filter | Multiple sections | Filter data by decade range |
| Download button | Each chart | Export chart as PNG or SVG |
| Statistical report download | Section 9 | Download full report as HTML/PDF |
| Search / filter | Dataset preview | Filter rows by value or column |
| Sort | Dataset preview | Sort by any column ascending/descending |

---

## 6. Technology Stack

| Tool | Purpose |
|---|---|
| Python 3.x | Core analysis language |
| pandas | Data loading, cleaning, aggregation |
| numpy | Numerical computations, statistics |
| scipy.stats | Shapiro-Wilk, t-tests, ANOVA, Mann-Whitney, chi-square, regression |
| statsmodels | OLS regression, confidence intervals, multiple regression |
| matplotlib / seaborn | Static charts and QQ plots |
| Plotly / Plotly Express | Interactive charts, heatmaps, scatter, violin, box plots |
| Dash (or Streamlit) | Interactive web dashboard framework |
| Jupyter Notebook | Exploratory analysis and development |
| scikit-learn | Feature importance, preprocessing (optional) |

**Recommended framework:** Plotly Dash (for full interactivity and custom layout control)
**Alternative:** Streamlit (faster to prototype, slightly less layout control)

---

## 7. File Structure

```
project/
├── data/
│   └── data_random_10000 (1).csv           # Raw dataset
├── notebooks/
│   ├── 01_data_cleaning.ipynb              # Data loading, cleaning, type inference
│   ├── 02_eda.ipynb                        # EDA for all features
│   ├── 03_statistical_tests.ipynb          # Hypothesis tests, ANOVA, chi-square
│   ├── 04_correlation_analysis.ipynb       # Pearson, Spearman, heatmaps
│   └── 05_regression_analysis.ipynb        # Regression models, feature importance
├── dashboard/
│   ├── app.py                              # Main Dash/Streamlit application
│   ├── data_loader.py                      # CSV parsing, type inference, cleaning
│   ├── stats_engine.py                     # All statistical computations
│   ├── plot_factory.py                     # Plotly figure generators per type
│   ├── layout.py                           # Dashboard section layouts
│   └── assets/
│       └── style.css                       # Custom dark theme CSS
├── outputs/
│   ├── figures/                            # Exported charts
│   └── statistical_report.html             # Final report
├── plan.md                                 # This file
└── README.md                               # Setup and run instructions
```

---

## 8. Key Hypotheses to Test

| # | Hypothesis | Expected Direction | Test |
|---|---|---|---|
| H1 | Energy has increased over decades | ↑ Increasing | ANOVA / Linear Regression |
| H2 | Acousticness has decreased over decades | ↓ Decreasing | ANOVA / Linear Regression |
| H3 | Loudness has increased (Loudness War) | ↑ Increasing (less negative dB) | Linear Regression |
| H4 | Danceability has increased in modern music | ↑ Increasing | ANOVA |
| H5 | Average track duration peaked in the 1970s–80s and is now shorter | ↓ Post-1980 | t-test / ANOVA |
| H6 | Explicit content has risen sharply post-2000 | ↑ Increasing | Chi-square / proportion test |
| H7 | Valence (musical happiness) has decreased in recent decades | ↓ Decreasing | ANOVA / Regression |
| H8 | Instrumentalness has declined with the rise of vocal pop/rap | ↓ Decreasing | Regression |

---

## 9. Deliverables

- [ ] `plan.md` — This project plan
- [ ] Cleaned dataset with `decade` and `duration_min` derived columns
- [ ] EDA notebook with distribution plots for all 19 features
- [ ] Statistical tests notebook with full hypothesis test results
- [ ] Correlation analysis notebook with Pearson and Spearman matrices
- [ ] Regression analysis notebook with trend models per feature
- [ ] Interactive dashboard (HTML/Dash app) with all 9 sections fully functional
- [ ] `dashboard.html` — Self-contained static version of the dashboard
- [ ] `statistical_report.html` — Exportable full report with all findings

---

## 10. Suggested Timeline

| Week | Phase | Tasks |
|---|---|---|
| Week 1 | Setup + Data Cleaning | Environment, loading, type inference, derived columns |
| Week 2 | EDA | Distribution plots, descriptive stats for all 19 features |
| Week 3 | Statistical Tests | Normality, t-tests, ANOVA, chi-square, Mann-Whitney |
| Week 4 | Correlation + Regression | Heatmaps, Pearson/Spearman, regression models |
| Week 5 | Dashboard Build | Plotly Dash app, all 9 sections, interactive controls |
| Week 6 | Polish + Reporting | Final insights, downloads, QA, documentation |

---

## 11. Expected Key Findings (Literature-Supported Benchmarks)

- **Loudness War:** Loudness increased significantly from the 1980s onward due to digital mastering practices — expect loudness (dB) to trend upward with year.
- **Acoustic → Electronic shift:** Acousticness score drops sharply post-1960s coinciding with the electric guitar era and later digital production.
- **Shorter songs post-streaming:** Average duration has trended downward since streaming platforms emerged (~2010+), incentivised by per-stream royalty models.
- **Sadder modern music:** Multiple studies (e.g., *PNAS 2012*) report declining valence in popular music — expect negative valence trend.
- **More energetic and danceable:** Modern pop and electronic music is expected to trend upward in energy and danceability.
- **Popularity score inflation:** Recent tracks are likely to show higher Spotify popularity scores due to recency bias in the platform algorithm.
