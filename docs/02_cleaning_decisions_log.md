# Cleaning Decisions Log

All cleaning was done on `df_copy`; the raw `df` was never changed. Flag columns record every touched row.

## Missing values
| Column | Missing | Treatment | Reason |
|---|---|---|---|
| age | 55 (6.9%) | Median (38) | Numeric, with a few unrealistic values, so median is safer than mean |
| device | 29 (3.6%) | "Unknown" | Not recorded; guessing would invent data |
| watch_duration | 24 (3.0%) | Median of same genre | Session length depends on genre; computed from realistic sessions only (0–120 min) |
| rating | 430 (53.8%) before dedupe | Left blank, `has_rating` flag | Most viewers never rate; rated and unrated sessions behave the same (61.2% vs 59.1% completion) |
| subtitles_used | 175 (21.9%) | "Unknown" | A blank is not "No" |

## Duplicates (800 → 750 rows)
- Session key = user_id + content_title + watch_date + start_time.
- 35 exact duplicates (all 15 columns identical) → dropped.
- 15 near-duplicates (only `device` differed, i.e. a re-login) → kept one row; preferred a row with a known device, otherwise the first logged.
- Checked: no genuine re-watches were removed; all 665 unique users still present; no duplicates hiding behind date formats.

## Outliers and invalid values
| Problem | Rows | Method | Treatment |
|---|---|---|---|
| Negative watch_duration | 32 | Business rule (time can't be < 0) | Absolute value (5.99 vs 6.39 MB/min shows only the sign is wrong) |
| watch_duration > 120 min | 29 | Business limit + IQR upper fence (94) | Genre median; nothing exists between 105 and 194 min, so any limit in that gap gives the same result |
| Age < 13 | 12 | Business limit | Median age |
| Age > 100 | 8 | Business limit + IQR upper fence | Median age |

Why not drop? Those rows still hold valid genre, device, rating and completion. Why not cap at the fence? Capping 1,260 to ~94 would pretend they were real long sessions. IQR alone misses ages 2, 3, 5 because the lower fence is negative, so business limits were needed. `data_consumed_mb` was *not* changed for the 29 extreme rows (about 4,100 MB each); use the median or exclude them for data-use analysis.

## Data types
`watch_duration` text → float; `age` float → int64; `rating` → Int64 (keeps blanks); label columns → category (memory 448 KB → 168 KB, no values changed); `user_id` stays text.

## Dates and times
- `watch_date` had 3 formats (345 dd-mm-yyyy, 217 d/m/yyyy, 188 dd-Mon-yy), each parsed with its own format. Slash dates are day/month because the second number never exceeds 6, matching Jan–Jun.
- `start_time` mixed 12-hour (346 rows) and 24-hour (404 rows); 24-hour rows reach hour 23. Checks: 0 PM rows with hour < 12, 0 "12 AM" rows with hour ≠ 0.

## Engineered features
| Feature | Rule |
|---|---|
| age_group | Teen 13–19 · Young Adult 20–34 · Adult 35–54 · Senior 55+ |
| prime_time | Start hour 19–22 |
| time_slot | Morning 5–11 · Afternoon 12–16 · Evening 17–20 · Night 21–4 |
| completion_bucket | Dropped-off < 25% · Partial 25–<90% · Full ≥ 90% (credits-stopping) |
| day_of_week, month, is_weekend, start_hour, watch_timestamp | From the parsed timestamp |
