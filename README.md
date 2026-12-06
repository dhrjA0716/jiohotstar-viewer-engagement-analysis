<div align="center">

<img src="assets/banner.png" alt="JioHotstar Viewer Engagement Analysis Report" width="100%"/>

# JioHotstar Viewer Engagement – Data Cleaning & EDA Report

**How do people really watch on Hotstar, and what should the content team do about it?**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data%20cleaning-150458?logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/seaborn-visualisation-4C8CBF)
![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/status-complete-2ea44f)

*Built as part of the **WsCube Tech – Data Science & AI Program** · Role: Data Analyst*

[📄 Business report](docs/01_business_report.md) · [📊 Presentation (PPT)](presentation/JioHotstar_Viewer_Engagement_Report.pptx) · [🧹 Cleaning decisions](docs/02_cleaning_decisions_log.md) · [🗂️ Data dictionary](docs/03_data_dictionary.md) · [📓 Full notebook export (PDF)](reports/JioHotstar_Full_Notebook_Export.pdf)

</div>

> **Disclaimer:** This is a learning/portfolio project on a practice dataset. It is not affiliated with, or endorsed by, JioHotstar / JioStar. The banner uses a custom design, not the official logo.

---

## 1. The business problem

Every quarter the content team decides **which shows get renewed, which time slots change, and where viewers drop off mid-episode**. For this quarter the backend team exported viewing-session logs (`hotstar_viewer_engagement.csv`), but the file was never cleaned:

<img src="assets/business_problem.png" alt="Business problem summary" width="100%"/>

- Different servers logged **dates and times in different formats**.
- The app crashed mid-session in some cases, leaving **missing values**.
- A tracking script fired twice on reconnects, creating **duplicate sessions**.

As the analyst who received this file, my job was to **fix the data properly first, then find out what it says about viewer behaviour** and turn it into actions the strategy team can use.

## 2. TL;DR – what the content team should do

| # | Finding | Action |
|---|---------|--------|
| 1 | **Tablet is the weak device.** Viewers finish 54.5% of an episode on tablet vs 65.5% on laptop; 17.9% of tablet sessions stop before 25% (laptop: 2.2%). Worst case: **tablet in the morning (44.8% completion)** | Audit the tablet playback experience, starting with mornings. Don't push long titles to tablet users yet |
| 2 | **Mornings lose viewers.** Morning sessions finish 56.1% vs Afternoon 63.4% and Night 62.3% | Put anchor / renewal-critical titles in Afternoon and Night; test shorter formats in the morning |
| 3 | **Drama, Thriller, News and Comedy carry the viewing**; Kids is last; Cricket (IPL) is mid-table | Protect these slots. Use Reality Show, News and Drama as anchors; test changes for Devotional on Smart TV and Kids on Mobile |
| 4 | **No IPL peak in this data**, but overall viewing grows strongly in May–June | Do not plan around an IPL peak from this data; find out what drove May–June |
| 5 | **Ratings and subscription plan are weak decision signals** (54% of sessions unrated; genre ratings are statistically indistinguishable) | Use completion, drop-off and watch time to rank shows; show the rating prompt more often |

## 3. Dataset

| | |
|---|---|
| File | `hotstar_viewer_engagement.csv` (raw, uncleaned export) |
| Size | 800 rows (one per viewing session) × 15 columns |
| Period | 2 Jan – 30 Jun 2024 |
| Content | 31 titles · 9 genres · 7 languages · 12 Indian cities |
| Fields | user, age, city, plan, device, subtitles · watch date & start time · duration, % completed, data used (MB), rating |

Full column list: [Data dictionary](docs/03_data_dictionary.md).

## 4. My approach (step by step)

| Step | Work | Why it matters |
|------|------|----------------|
| 1 | Load the raw CSV and create a working copy (`df_copy`) | The raw export stays untouched, so every change can be proven and reversed |
| 2 | Handle missing values, **one rule per column** | Different gaps need different treatment |
| 3 | Remove duplicate sessions (exact + near-duplicates) | Repeats would inflate views by ~6% |
| 4 | Outlier & invalid-value treatment (IQR + business limits) | Wrong values distort averages and charts |
| 5 | Fix data types | Correct types, 63% less memory, no values changed |
| 6 | Standardise dates and times | 3 date formats and 12h/24h times become one timestamp |
| 7 | Feature engineering | `age_group`, `prime_time`, `time_slot`, `completion_bucket`, `day_of_week`, `is_weekend` |
| 8 | Univariate → bivariate → multivariate analysis | From "what is typical" to "what drives engagement" |
| 9 | Statistical checks (Kruskal-Wallis, chi-square, Welch t-test) | Separate real differences from chance |
| 10 | Business findings and an honest list of judgement calls | So the manager knows how far to trust each number |

## 5. Decisions I took while cleaning (and why)

Every drop-vs-fill choice is documented. Full log with trust levels: [docs/02_cleaning_decisions_log.md](docs/02_cleaning_decisions_log.md).

| Problem | Rows | Decision | Why |
|---|---|---|---|
| Duplicate sessions | 50 (6.25%) | **Dropped**: 35 exact copies + 15 same-session repeats where only `device` differed | Every measurement matched; a person cannot start the same show at the same minute on two devices and use identical data |
| Missing `age` | 55 (6.9%) | **Filled** with median (38) | A few impossible ages (like 145) make the mean unsafe |
| Missing `device` | 29 (3.6%) | **Filled** with `"Unknown"` | Guessing the most common device would invent data |
| Missing `subtitles_used` | 175 (21.9%) | **Filled** with `"Unknown"` | A blank is not the same as "No" |
| Missing `watch_duration` | 24 (3.0%) | **Filled** with median of the same genre | Session length depends on genre |
| Missing `rating` | ~54% | **Left blank** + `has_rating` flag | Most viewers never rate; filling would create opinions that do not exist |
| Negative durations | 32 (4.3%) | **Corrected** (absolute value) | Data per minute (5.99 MB/min) matches normal sessions (6.39), so only the sign is wrong |
| Durations > 120 min | 29 (3.9%) | **Treated as invalid** (genre median) | 195–1,260 min is impossible, and these rows also have ~4,100 MB of data use |
| Ages < 13 or > 100 | 20 (2.7%) | **Replaced** with median age | Ages 2, 3, 5, 121, 145 are not real account holders |
| Mixed dates / times | all | **Parsed per format** | One guess for all formats would give wrong dates; 8/4/2024 settled by evidence (second number never > 6) |

**Flag columns** (`age_was_missing`, `duration_outlier`, `has_rating`, …) record every changed row, so nothing is hidden.

<img src="images/03_duration_before_vs_after.png" alt="Watch duration before vs after outlier treatment" width="100%"/>

*Outlier treatment worked: the average session length fell from a misleading ~57 min to ~38 min (median unchanged at 38), and the spread shrank about 6×.*

## 6. Findings with charts

### 6.1 The typical session
A typical session lasts **~38 minutes** and the viewer watches **~63% of the episode**. Only 8.5% of sessions finish at exactly 100%, and 73% end somewhere in the middle.

<img src="images/04_univariate_distributions.png" alt="Univariate distributions" width="100%"/>

### 6.2 Device matters – the clearest finding
Laptop viewers finish the most; tablet viewers the least. The gap is statistically reliable (**p = 0.031** for completion; **p = 0.0007** for drop-off), and holds in 8 of 9 genres.

<img src="images/06_completion_by_device.png" alt="Average completion by device" width="70%"/>

### 6.3 Where and when viewers leave
Tablet in the morning is the worst combination: **44.8% completion**, 16 points below every other session (p = 0.002).

<img src="images/14_tablet_morning_dropoff.png" alt="Tablet and morning drop-off" width="100%"/>

<img src="images/07_device_genre_heatmap.png" alt="Device and genre heatmap" width="100%"/>

### 6.4 What people watch
Drama, Thriller, News and Comedy hold roughly half of all watch time. Cricket (IPL) is mid-table; Kids is last.

<img src="images/09_top_genres.png" alt="Top genres by watch time and sessions" width="100%"/>

### 6.5 Growth over time and the IPL question
Weekly watch time dips in March–April, then climbs steadily into June. I checked for an IPL effect and **could not find one**: the IPL window is slightly quieter per day than the rest of the period, and IPL-titled sessions even appear in January, February and June, outside the real season. This points to a **data-quality issue to raise with the backend team**.

<img src="images/10_weekly_trend_ipl.png" alt="Weekly watch time trend with IPL window" width="100%"/>

<img src="images/11_ipl_effect_check.png" alt="IPL effect check" width="100%"/>

### 6.6 What does *not* drive engagement
- **Ratings:** genre differences are not reliable (p = 0.81) and over half the sessions are unrated.
- **Subscription plan:** Super Plan sessions are ~5 min longer than Mobile Plan, but not conclusive (p = 0.07); plans overlap in every chart.
- **Age:** unrelated to watch time, completion or data use (|r| ≤ 0.03).

<img src="images/05_duration_by_plan.png" alt="Watch duration by plan" width="100%"/>

<img src="images/08_rating_by_genre.png" alt="Rating by genre" width="100%"/>

### 6.7 Data use rises in a straight line with watch time
Correlation **r = 0.81**, about **6 MB per minute on every device and plan**. If Premium / Super are meant to stream in higher quality, this data does not show it, so the product team should check.

<img src="images/13_data_vs_watch_time.png" alt="Data consumed vs watch time" width="80%"/>

<img src="images/12_pairplot.png" alt="Pair plot" width="100%"/>

## 7. Limitations (honest read of the results)

- Some group sizes are small (e.g. device × genre cells, 25 "Unknown" device sessions), so those are **directions to test, not proof**.
- The age field has a false spike at 38 caused by the median fill; do not read it as an audience group.
- Genre-level differences in completion are not statistically significant (p = 0.68).
- The dataset covers only 800 sessions across six months, and the IPL pattern contradicts the real calendar, so the IPL conclusion is about *this data*, not about Hotstar in general.

## 8. Repository structure

```
jiohotstar-viewer-engagement-analysis/
├── README.md                      <- you are here
├── assets/                        banner, logo, problem graphic
├── images/                        charts used in this report
├── docs/
│   ├── 01_business_report.md      report for the business manager
│   ├── 02_cleaning_decisions_log.md
│   └── 03_data_dictionary.md
├── presentation/
│   └── JioHotstar_Viewer_Engagement_Report.pptx
├── reports/
│   └── JioHotstar_Full_Notebook_Export.pdf
├── notebooks/                     put your .ipynb here
├── data/                          put hotstar_viewer_engagement.csv here
├── requirements.txt
├── .gitignore
└── LICENSE
```

## 9. How to run it yourself

```bash
git clone https://github.com/<your-username>/jiohotstar-viewer-engagement-analysis.git
cd jiohotstar-viewer-engagement-analysis
python -m venv venv
venv\Scripts\activate          # Windows   (Mac/Linux: source venv/bin/activate)
pip install -r requirements.txt
jupyter notebook notebooks/
```

Put the raw CSV in `data/` and update the path in the first notebook cell.

## 10. Skills demonstrated

Data cleaning (missing values, duplicates, outliers, dtypes, mixed date/time formats) · feature engineering · EDA · statistical testing · data storytelling · business recommendations · pandas · numpy · matplotlib · seaborn · scipy.

## 11. About me

**[Your Name]** – Data Science student at WsCube Tech
🔗 [LinkedIn](https://www.linkedin.com/in/your-profile) · 💻 [GitHub](https://github.com/your-username) · ✉️ your-email@example.com
