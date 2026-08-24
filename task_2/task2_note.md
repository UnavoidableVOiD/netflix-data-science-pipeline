# Data Science Internship — Task 2: Exploratory Data Analysis (EDA) Notes

## 1. Executive Summary
This document outlines the analytical methodology, statistical observations, visual findings, and strategic catalog insights gathered during **Task 2 (Exploratory Data Analysis)** on the preprocessed Netflix dataset (`cleaned_netflix_dataset.csv`).

---

## 2. Structural & Statistical Findings

- **Total Catalog Records:** 8,790 entries across 15 attributes.
- **Categorical Columns Evaluated:** `type`, `rating`, `country`, `primary_genre`.
- **Numerical Features Analyzed:** `release_year`, `year_added`, `duration_num`.

---

## 3. Key Insight Highlights

### A. Catalog Composition by Type
- **Movies:** 6,126 titles (**69.69%**)
- **TV Shows:** 2,664 titles (**30.31%**)
- *Observation:* Movies comprise over two-thirds of the streaming library, indicating a historical preference toward movie licensing over multi-season series acquisitions.

### B. Geographic Production Hotspots
1. **United States:** 3,240 titles
2. **India:** 1,057 titles
3. **United Kingdom:** 638 titles
4. **Pakistan:** 421 titles
5. **Canada:** 271 titles

*Observation:* While North America and Western Europe dominate total output, India represents the fastest-growing market for localized feature films.

### C. Genre & Content Classification Trends
- **Top 3 Genres:** 
  1. **Dramas:** 1,599 titles
  2. **Comedies:** 1,210 titles
  3. **Action & Adventure:** 859 titles
- **Audience Rating Focus:** TV-MA (Mature Audiences) and TV-14 constitute the vast majority of platform content, reflecting a targeting strategy centered around adult demographics.

### D. Temporal Expansion Trends (2015 – Present)
- The platform experienced exponential library growth between **2016 and 2019**, driven by original production scaling.
- Peak acquisition velocity occurred in **2019**, with a gradual shift toward content prioritization and retention in subsequent years.