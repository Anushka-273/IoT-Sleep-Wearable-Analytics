# IoT Sleep Wearable Analytics

**Course:** IoT Data Analytics and Visualization (MSCCS26103), M.Sc. Computer Science, Semester I, Vishwakarma University, Pune (2026-27)
**Student:** Anushka Kulkarni  **Guide:** Dr. Anupriya Kamble  **Domain:** Healthcare / Wearables

This repository holds two linked projects built on the public **Fitbit Fitness Tracker** dataset (minute-level sleep data from wrist-worn accelerometers).

| | Project | Live link (view-only) |
|---|---|---|
| 1 | **Statistical and Time-Series Analysis of Sleep-Related Wearable Sensor Data** (Unit 3, Analytics) | [Google Colab notebook](https://colab.research.google.com/drive/15E8dqxd8m0Er28i5wgHKluZwzoacvESJ) |
| 2 | **Sleep Sensor Trend and Pattern Visualization Dashboard** (Unit 4, Dashboard) | [Google Data Studio dashboard](https://datastudio.google.com/reporting/447e54ac-f431-432e-aa58-d21e370617d0) |

Both links open in view mode for anyone with the link. Only the owner can edit them.

## Repository contents

```
project1-colab-analysis/
    Anushka_Kulkarni_Project1_Sleep_Analysis.ipynb   full notebook with outputs
    figures/                                          charts produced by the notebook
project2-datastudio-dashboard/
    screenshots/                                      one image per dashboard page
reports/
    Anushka_Kulkarni_Project1_Report.docx
    Anushka_Kulkarni_Project2_Report.docx
```

## Project 1: analysis (Python, Google Colab)

Pipeline: load and validate data, rebuild sleep episodes from 1-minute epochs, then descriptive statistics, trend analysis, weekly periodicity, weekday vs weekend comparison, a mixed-effects model, a forecast evaluation, and export of clean CSVs for the dashboard.

Key results (375 nights, 16 participants, 11 Apr - 11 May 2016):

- Mean sleep **7.03 h** (SD 1.55). **44.3%** of nights were shorter than 7 h. Median sleep efficiency was **94.3%**.
- No significant month-long trend (Kendall tau with Benjamini-Hochberg correction).
- Clear weekly rhythm (Kruskal-Wallis p = 0.0035). Saturday nights were about **+45 min** longer.
- Weekend wake time was **+53 min** later (p = 0.011). Median social jet-lag was **46 min**.
- Mixed model: weekend nights were **+32 min** longer (p < 0.001). Daily steps had no significant effect.
- Next-night forecast: personal running mean MAE 58 min vs naive 79 min.

![Cohort trend](project1-colab-analysis/figures/03_cohort_trend.png)

### Run it yourself
Open the Colab link and choose **File > Save a copy in Drive**, then **Runtime > Run all**. The notebook downloads the dataset from Zenodo automatically.

## Project 2: dashboard (Google Data Studio)

An interactive dashboard built from the cleaned nightly data exported by Project 1. It has a date range, participant and weekday/weekend filters. Its three pages are:

1. **Overview**: KPI scorecards and the nightly average sleep trend against the 7 h guideline.
2. **Weekly Patterns**: sleep by night of week, weekday vs weekend sleep and sleep timing.
3. **Participants & Alerts**: average sleep per participant and a table of flagged nights.

## Data

Furberg R., Brinton J., Keating M., Ortiz A. (2016). *Crowd-sourced Fitbit datasets 03.12.2016-05.12.2016.* Zenodo. https://doi.org/10.5281/zenodo.53894 (CC BY 4.0). Also on Kaggle as "FitBit Fitness Tracker Data".

Wellness thresholds (7 h of sleep, 85% efficiency) are used for descriptive flags only. They are not clinical diagnoses.
