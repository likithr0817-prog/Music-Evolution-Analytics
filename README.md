# Evolution of Music — Interactive Statistical Analysis Dashboard

A data analytics project exploring how musical characteristics have changed
across 100 years of recorded music (1920–2020), using 10,000 Spotify tracks.

---

## Project Overview

Music has changed dramatically over the past century. This project answers the
question: **How have audio features like energy, danceability, loudness, and
mood evolved decade by decade?**

Using a Spotify dataset of 10,000 tracks, we apply descriptive statistics,
hypothesis testing, correlation analysis, and regression analysis to uncover
measurable trends in the evolution of music.

---

## Dataset

| Property | Value |
|---|---|
| **File** | `data_random_10000 (1).csv` |
| **Tracks** | 10,000 Spotify songs |
| **Year range** | 1920 – 2020+ |
| **Source** | Spotify audio features API |

### Dataset Columns

| Column | Type | Description |
|---|---|---|
| `year` | Integer | Release year of the track |
| `release_date` | String | Full release date (YYYY-MM-DD) |
| `name` | String | Track name |
| `artists` | String | Artist(s) |
| `id` | String | Spotify track ID |
| `popularity` | Integer | Spotify popularity score (0–100) |
| `duration_ms` | Integer | Track duration in milliseconds |
| `explicit` | Integer | Explicit flag (0 = no, 1 = yes) |
| `acousticness` | Float | How acoustic a track sounds (0–1) |
| `danceability` | Float | How suitable for dancing (0–1) |
| `energy` | Float | Intensity and activity level (0–1) |
| `instrumentalness` | Float | Likelihood of no vocals (0–1) |
| `liveness` | Float | Presence of live audience (0–1) |
| `loudness` | Float | Overall loudness in dB (−60 to 0) |
| `speechiness` | Float | Presence of spoken words (0–1) |
| `tempo` | Float | Estimated tempo in BPM |
| `valence` | Float | Musical positiveness (0 = sad, 1 = happy) |
| `key` | Integer | Musical key (0–11, Pitch Class) |
| `mode` | Integer | Modality: 1 = major, 0 = minor |

---

## Project Objectives

1. How have energy, danceability, loudness, and mood changed decade by decade?
2. Has music become louder over time (Loudness War)?
3. Are modern songs getting shorter?
4. Has explicit content increased post-2000?
5. What is the relationship between audio features and popularity?
6. Has music shifted from acoustic to electronic production?

---

## Project Files

```
mini/
├── dashboard.html                   ← Interactive web dashboard (open in browser)
├── data_random_10000 (1).csv        ← Spotify dataset (10,000 tracks)
├── papaparse.min.js                 ← CSV parsing library (required by dashboard)
├── Spotify_Analysis.ipynb           ← Python exploratory analysis (Google Colab)
├── Spotify_Music_Evolution_Analysis.xlsx ← Excel summary of findings
├── plan.md                          ← Detailed project plan
├── requirements.txt                 ← Python packages needed for the notebook
└── README.md                        ← This file
```

---

## Technologies Used

### Dashboard (Browser-based — no installation needed)

| Technology | Version | Purpose |
|---|---|---|
| HTML5 / CSS3 | — | Dashboard structure and styling |
| JavaScript (ES6) | — | All interactivity and computations |
| [Plotly.js](https://plotly.com/javascript/) | 2.27.0 | Interactive charts (loaded from CDN) |
| [PapaParse](https://www.papaparse.com/) | 5.x | CSV parsing (`papaparse.min.js`, local file) |

> **Important:** The dashboard is fully self-contained. The CSV data is embedded
> directly inside `dashboard.html` as a JavaScript variable. No server or Python
> is required to run the dashboard.

### Python Notebook (Google Colab)

| Package | Purpose |
|---|---|
| `pandas` | Data loading, cleaning, and aggregation |
| `numpy` | Numerical computations |
| `matplotlib` | Static charts and plots |
| `seaborn` | Statistical visualisations |
| `os`, `zipfile` | File handling (Python standard library — no install needed) |
| `google.colab` | File upload widget (Colab built-in — not available locally) |

---

## Installation

### To Run the Dashboard

No installation is required.

**Requirements:**
- A modern web browser (Chrome, Firefox, Edge, or Safari)
- Both `dashboard.html` and `papaparse.min.js` must be in the **same folder**
- An internet connection (to load Plotly.js from CDN)

**Steps:**
1. Make sure `dashboard.html` and `papaparse.min.js` are in the same folder.
2. Double-click `dashboard.html` to open it in your browser.
3. The dashboard loads automatically — no setup required.

---

### To Run the Python Notebook

The notebook (`Spotify_Analysis.ipynb`) was built for **Google Colab**.

**Option A — Google Colab (recommended):**
1. Go to [colab.research.google.com](https://colab.research.google.com)
2. Click **File → Upload notebook** and upload `Spotify_Analysis.ipynb`
3. Run each cell in order
4. When prompted, upload `data_random_10000 (1).csv` using the file upload widget

**Option B — Local Jupyter Notebook:**
1. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```
2. Install Jupyter if not already installed:
   ```bash
   pip install notebook
   ```
3. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
4. Open `Spotify_Analysis.ipynb`
5. Replace the `google.colab` file-upload cell with:
   ```python
   import pandas as pd
   df = pd.read_csv("data_random_10000 (1).csv")
   ```

---

## Dashboard Features

The dashboard is divided into six tabs:

| Tab | Contents |
|---|---|
| **Overview** | Total tracks, year range, popularity distribution, tracks per decade |
| **Explore** | Select any audio feature — view histogram, box plot, or scatter plot |
| **Trends** | Line charts showing how each feature changed across decades |
| **Correlations** | Pearson correlation matrix between all numeric features |
| **Hypothesis Tests** | t-tests, ANOVA, Mann-Whitney U — with p-values and plain-English results |
| **Key Findings** | Auto-generated narrative summary of the most important discoveries |

---

## Key Hypotheses Tested

| Hypothesis | Expected Result |
|---|---|
| Energy has increased over decades | ↑ Increasing |
| Acousticness has decreased over decades | ↓ Decreasing |
| Loudness has increased (Loudness War) | ↑ Increasing (less negative dB) |
| Danceability has increased in modern music | ↑ Increasing |
| Songs are getting shorter post-streaming | ↓ Decreasing post-2010 |
| Explicit content has risen sharply post-2000 | ↑ Increasing |
| Valence (musical happiness) has declined | ↓ Decreasing |

---

## File Connection Check

| Connection | Status |
|---|---|
| `dashboard.html` loads `papaparse.min.js` | ✅ `<script src="papaparse.min.js">` — must be in same folder |
| `dashboard.html` loads Plotly.js | ✅ CDN: `https://cdn.plot.ly/plotly-2.27.0.min.js` |
| `dashboard.html` reads the CSV dataset | ✅ CSV data is **embedded inline** inside `dashboard.html` as a JS variable — no file fetch needed |
| `Spotify_Analysis.ipynb` reads the CSV | ✅ Loaded via `pd.read_csv()` after upload in Colab |

---

## Notes for College Submission

- The dashboard runs entirely in the browser with **zero backend setup**.
- All statistical computations (mean, median, standard deviation, skewness,
  kurtosis, t-tests, ANOVA, correlations, regression) are performed in
  JavaScript inside `dashboard.html`.
- The Python notebook provides supplementary exploratory analysis and was used
  for initial data inspection on Google Colab.
- `papaparse.min.js` must stay in the same folder as `dashboard.html`.
- If submitting as a zip file, include: `dashboard.html`, `papaparse.min.js`,
  `data_random_10000 (1).csv`, `Spotify_Analysis.ipynb`, and this `README.md`.
