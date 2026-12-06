# Data Dictionary

## Raw columns
| Column | Type (cleaned) | Description |
|---|---|---|
| user_id | text | Viewer identifier (665 unique in 750 cleaned sessions) |
| content_title | category | One of 31 titles |
| genre | category | Drama, News, Comedy, Thriller, Devotional, Regional Cinema, Cricket, Reality Show, Kids |
| language | category | One of 7 languages |
| device | category | Smart TV, Mobile, Laptop, Tablet, Unknown |
| subscription_plan | category | Free, Mobile Plan, Super Plan, Premium Plan |
| city | category | One of 12 Indian cities |
| age | int | Viewer age (cleaned range 13–65) |
| watch_date | datetime | Date of session (raw had 3 formats) |
| start_time | text | Session start (raw mixed 12h / 24h) |
| watch_duration | float | Minutes watched (raw text like "52 min") |
| percent_completed | float | % of the episode completed (0–100) |
| data_consumed_mb | float | Data used in the session (MB) |
| rating | Int64 | 1–5 stars; blank when not rated |
| subtitles_used | category | Yes, No, Unknown |

## Flag columns (audit trail)
age_was_missing · duration_was_missing · has_rating · duration_was_negative · duration_outlier · age_outlier

## Engineered columns
watch_timestamp · start_hour · day_of_week · month · is_weekend · age_group · prime_time · time_slot · completion_bucket
