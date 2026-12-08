# Spotify Tracks Exploratory Data Analysis (EDA)

## Project Overview
This project presents an Exploratory Data Analysis (EDA) on the **Spotify Tracks Dataset** for the *Introduction to Data Science* course at Sapir Academic College. Its objective is to audit data quality, examine distributions and relationships across audio features and track popularity, test the robustness of key findings against analytical choices, and summarize actionable catalog insights.

**Core Research Questions:**
1. How complete and reliable are the catalog variables, and how do we separate impossible values (`duration_ms == 0`, `tempo == 0`) from ambiguous zero values (`popularity == 0`) without destructive row deletion?
2. What are the distributions and key summary metrics (`mean`, `median`, `IQR`, `std`, `variance`) of core numeric and categorical variables, and how do outlier methods (`IQR`, `Z-score`, `MAD`) compare?
3. How strongly are audio and engagement variables associated (such as `energy` vs. `loudness` versus `danceability` vs. `popularity`), and do overall patterns shift across genres?
4. How sensitive are our conclusions to alternative statistics, outlier removal, and genre slicing?

## Dataset Description
- **Source & Link:** Spotify Dataset for ML Practice (from Kaggle, available on [Kaggle](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset) and loaded via a public mirror URL in the Colab notebook).
- **Scale:** Approximately **114,000 rows** and **21 columns** (structured across multiple musical genres, where a `track_id` can appear across more than one genre).
- **Key Variables:**
  - `popularity`: Track popularity score (`0–100`), including a notable spike at `0` (`pop_zero`).
  - `duration_ms`: Track duration in milliseconds.
  - `danceability`, `energy`, `loudness`, `valence`, `tempo`: Musical and acoustic attributes.
  - `explicit`, `mode`, `time_signature`, `track_genre`: Categorical and structural descriptors across **114 genres**.

## Tools and Libraries
- **Language & Environment:** Python 3 in **Google Colab**
- **Core Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`

## Analysis
- **Data Quality & Cleaning:** Inspected missingness and duplicate/multi-genre `track_id` rows, masked impossible values (`duration_ms == 0`, `tempo == 0`, `time_signature == 0`) with `.mask()`, flagged ambiguous zero-popularity rows (`pop_zero`), and tracked cleaning impacts using relative percentage change (`change_%`).
- **Univariate & Outlier Analysis:** Computed location, spread, and quartile statistics, plotted distributions (including log scales for skewed durations), examined categorical frequencies and rare categories, and compared `IQR`, `Z-score`, and `MAD` outlier detection alongside a distinction between statistical outliers and genuine data errors.
- **Relationships, Robustness & From-Scratch Check:** Compared Pearson and Spearman correlations, analyzed group differences and genre-level subgroups, stress-tested an initial conclusion across alternative metrics, outlier filters, and genre slices, and implemented mean, variance, and standard deviation from scratch (`ddof=0` vs. `pandas` `ddof=1`).

## Key Findings
1. **Strong Acoustic Coupling vs. Weak Global Popularity Correlation:** `energy` and `loudness` show a strong positive correlation (Pearson $r \approx 0.764$), whereas global `danceability` and `popularity` show near-zero correlation overall (Spearman $\rho \approx 0.031$).
2. **Genre Subgroups Reveal Distinct Patterns:** Examining `danceability` vs. `popularity` across individual genres (`pop`, `hip-hop`, `classical`, `ambient`) highlights clear genre differences masked by aggregating all 114 genres together.
3. **Zero-Popularity Tracks Form a Distinct Group:** Roughly **~14%** of rows have `popularity == 0`, making median/`IQR` and explicit flagging (`pop_zero`) more informative than unadjusted averages alone.

![Distributions](figures/distributions.png)
![Genre Trends](figures/genre_trends.png)

## How to Run
1. Open `analysis.ipynb` in **Google Colab** (or upload it via `File -> Upload notebook`).
2. Run all cells sequentially (`Runtime -> Run all`). The notebook fetches the dataset directly from its public URL, so no manual local dataset upload is required unless you choose to load a local CSV file.
3. No extra `pip install` commands are needed beyond standard Google Colab packages (`pandas`, `numpy`, `matplotlib`, `seaborn`).

## Limitations
- **Static Snapshot & Observational Data:** The dataset represents a static catalog snapshot without listening timestamps, user stream counts, or release dates, and correlations do not imply causation.
- **Repeated `track_id` & Ambiguous Zeros:** Multi-genre tracks can appear more than once across genre slices, and `popularity == 0` cannot be definitively separated between zero actual streams and catalog/scoring defaults from this dataset alone.
