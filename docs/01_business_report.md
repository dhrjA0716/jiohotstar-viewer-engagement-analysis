# Business Report: Hotstar Viewer Engagement (Jan–Jun 2024)

**Prepared for:** Content Strategy Manager  **Prepared by:** Data Analyst  **Data:** 800 logged sessions, cleaned to 750

---

## 1. Why this analysis was needed
The content team reviews performance every quarter to decide renewals, time-slot changes and where viewers drop off. The session-log export could not be used as delivered: mixed date/time formats, missing values from app crashes, and duplicate sessions from a double-firing tracking script. Decisions made on that file would have been wrong.

## 2. What was wrong with the data (and what it would have cost)
| Issue | Size | Effect if left in |
|---|---|---|
| Duplicate sessions | 50 rows (6.25%) | Views, data use and engagement overstated by about 6%, which matters when ranking shows for renewal |
| Impossible durations (negative, or 195–1,260 min) | 61 rows (8.1% of sessions) | Average session length looked like **57 min**; the real figure is **38 min** |
| Impossible ages (2, 3, 5, 121, 145) | 20 rows | Distorted age profile |
| Missing values | device 3.6%, age 6.9%, duration 3.0%, subtitles 21.9%, rating ~54% | Biased group comparisons |
| Mixed date/time formats | all rows | Weekly, monthly and time-slot trends impossible |

After cleaning, 171 of 750 sessions (22.8%) had at least one value filled, corrected or flagged. Every change is flagged in a column and the raw data is untouched.

## 3. Key findings
1. **Tablet is the weakest device.** Average completion is 54.5% vs 65.5% on laptop (overall 60.1%). 17.9% of tablet sessions stop before 25% of the episode, against 2.2% on laptop. Statistically reliable (p = 0.0007 for drop-off).
2. **Tablet + morning is the worst combination:** 44.8% completion across 37 sessions, 16 points below all other sessions; only 2 of 37 were watched to the end. The same device does well in the afternoon, so check *what* is shown on tablets in the morning before blaming hardware.
3. **Morning is the weakest time slot:** 56.1% average completion vs Afternoon 63.4% and Night 62.3%, and mornings hold 28.8% of all sessions.
4. **Prime time (7–11 PM) is not a magic window.** It has fewer drop-offs (9.1% vs 12.2%) but not more full completions, and only 19% of sessions start there.
5. **Genre:** Drama, Thriller, News and Comedy carry roughly half of all watch time. Kids is last. Reality Show has the highest completion and fewest drop-offs; Devotional the lowest completion and shortest sessions. These are directions to test (genre alone is not statistically significant, p = 0.68).
6. **No IPL peak in this data.** The IPL window is slightly quieter per day than the rest of the period, and IPL-titled sessions appear in months with no IPL matches (a data-quality flag for engineering).
7. **Viewing grows through the half-year**, especially May and June, but this growth is not tied to the IPL.
8. **Ratings and plan are weak signals.** About 54% of sessions have no rating; genre ratings cannot be told apart (p = 0.81). Plans overlap on almost every metric.
9. **Data use is ~6 MB per minute on every device and plan.** If higher plans should stream in higher quality, the data does not show it.

## 4. Recommendations
| Priority | Action | Owner (suggested) | Evidence |
|---|---|---|---|
| High | Audit tablet playback (video quality, buffering, resume and next-episode prompts), starting with mornings | Product / Engineering | Findings 1–2 |
| High | Schedule renewal-critical and anchor titles in Afternoon and Night slots; test shorter formats in the morning | Content Strategy | Finding 3 |
| High | Rank shows by completion, drop-off and watch time, **not** by average rating | Content Strategy | Finding 8 |
| Medium | Protect Drama, Thriller, News, Comedy slots; use Reality Show, News, Drama as anchors | Content Strategy | Finding 5 |
| Medium | Investigate what drove the May–June growth before the next renewal round | Analytics | Finding 7 |
| Medium | Check streaming quality per plan (Premium / Super vs Free) | Product | Finding 9 |
| Medium | Show the rating prompt more often to collect enough ratings | Product | Finding 8 |
| Data fix | Fix the double-firing tracking script, standardise date/time logging, and review IPL title tagging | Engineering | Section 2, finding 6 |

## 5. How far to trust each number
| Decision | Trust | Note |
|---|---|---|
| Duplicates removed | High | Repeats match on every measurement |
| Negative durations made positive | High | Data per minute matches normal sessions |
| Durations > 120 min treated as invalid | Medium | Every hours figure depends on this call |
| Missing duration filled with genre median | Medium | A guess based on genre |
| Age fills / replacements | Low (for age only) | Creates a false peak at age 38 |
| Rating left blank | Low for ratings | Not usable for ranking |
| Date and time parsing | High | Checked against the data (no PM / midnight rows shifted) |

## 6. Limits of this analysis
Small groups (e.g. device × genre cells) give directions, not proof. The sample is 800 sessions over six months. Correlation is not causation. Recommendations 1–3 are the most strongly supported by the statistics.

## 7. Next steps
1. Fix the logging issues at source.
2. Re-run this analysis on a full quarter of data.
3. A/B test a tablet playback fix and a morning schedule change.
4. Build a weekly completion / drop-off dashboard for the content team.
