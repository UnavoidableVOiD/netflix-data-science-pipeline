# Task 1: Data Cleaning & Preprocessing

## 1. Summary
This document records the observations, data quality findings, and transformations applied during **Task 1 (Data Cleaning & Preprocessing)** on the Netflix dataset. The primary objective was to convert raw, unformatted data into a standardized, error-free format ready for exploratory analysis and downstream modeling.

---

## 2. Dataset Overview
- **Raw File:** `Dataset.csv`
- **Initial Shape:** 8,790 rows × 10 columns
- **Output File:** `cleaned_netflix_dataset.csv`

---

## 3. Data Quality Issues Identified & Resolved

### A. Missing Values & Placeholders
- **Issue:** Several text columns (`director`, `country`) contained literal string placeholders `'Not Given'` rather than formal null values (`NaN`).
- **Audit Findings:**
  - `director`: 2588 `'Not Given'`
  - `country`: 287 `'Not Given'`
- **Resolution:** 
  1. Converted all `'Not Given'` entries to proper `np.nan` values.
  2. Imputed missing values in `director` as `'Unknown Director'` and `country` as `'Unknown Country'` to preserve record completeness during categorical aggregations.

### B. Duplicate Records
- **Audit Findings:** 0 exact duplicate rows detected in the raw dataset.

### C. Text Inconsistencies & Formatting
- **Issue:** Leading and trailing whitespaces present across text fields (`title`, `director`, `country`, `listed_in`).
- **Resolution:** Applied `.str.strip()` iteratively across all string fields.

---

## 4. Verification & Pipeline Status
- [x] Raw data ingested successfully via Pandas.
- [x] Audit for duplicates and null placeholders completed.
- [x] Text formatting and string cleanup verified.
- [x] Datetime and numeric transformations applied without data loss.
- [x] Exported clean dataset (`cleaned_netflix_dataset.csv`) for Task 2 (EDA).
