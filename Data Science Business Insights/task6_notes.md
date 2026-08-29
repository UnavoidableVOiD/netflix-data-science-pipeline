# Task 6 – Data Science Business Insights Dashboard

**Objective:** Build an end-to-end data science project that combines data analysis, predictive ML models, interactive visualizations, and strategic business recommendations — all delivered through a modern web dashboard.

---

## Project Summary

This task represents the culmination of the full data science pipeline built across Tasks 1–5 of the internship project. It synthesizes outputs from data cleaning, EDA, recommendation systems, trend forecasting, and ML classification into a single, unified interactive dashboard.

---

## Task Workflow

| Step | Task | Output |
|------|------|--------|
| **1** | Complete Data Analysis | KPI metrics, content distribution, top genres |
| **2** | Predictive Models | Polynomial Regression forecast + Logistic Regression classifier |
| **3** | Interactive Visualizations | SVG-based charts (donut, line, bar) with hover interaction |
| **4** | Business Recommendations | Strategic briefs on content, regional expansion, metadata ops |
| **5** | Professional Presentation | Dashboard report with tabbed briefing system |

---

## Dashboard Architecture

The dashboard is a **Vue 3 + Vite** single-page application (SPA), structured with five primary views accessible via a persistent sidebar:

```
dashboard/
├── src/
│   ├── App.vue                   # Shell: sidebar + topbar + routing
│   ├── main.js                   # App entry point
│   ├── style.css                 # Global CSS tokens (dark mode, glassmorphism)
│   ├── assets/
│   │   ├── netflix_data.json     # Full 8,790-title catalog metadata
│   │   ├── recs_data.json        # Pre-computed top-5 cosine similarity indices
│   │   └── model_data.json       # Exported Logistic Regression weights + vocabulary
│   └── components/
│       ├── DashboardHome.vue     # Overview: KPIs, donut chart, genre bar chart
│       ├── TrendsForecast.vue    # Growth line chart + ML forecast toggle
│       ├── ContentRecommender.vue# Search autocomplete + TF-IDF recommendation cards
│       ├── MLClassifier.vue      # Live browser-based LR inference with form inputs
│       └── StrategicReport.vue   # Tabbed executive briefing and business insights
```

---

## Machine Learning Models Integrated

### 1. Polynomial Regression (Trend Forecasting)
- **Purpose:** Forecast annual Netflix catalog additions from 2022–2026
- **Features:** `release_year` (2000–2021 historical data)
- **Model:** `sklearn.pipeline.make_pipeline(PolynomialFeatures(degree=2), LinearRegression())`
- **Performance:** R² = **0.797**, RMSE = **169.83 titles**
- **Forecast:** 1,192 → 1,666 titles/year by 2026

### 2. Logistic Regression (Content Classification)
- **Purpose:** Predict content type (Movie vs TV Show) from metadata
- **Features:** TF-IDF(150) on `primary_genre + rating + country` + scaled `release_year, year_added`
- **Accuracy:** `0.9983` | Exported weights power the live in-browser classifier
- **Implementation:** Weights, IDF vector, and vocabulary exported to `model_data.json`; inference runs fully in JavaScript via sigmoid activation

### 3. TF-IDF Cosine Similarity (Recommendation Engine)
- **Purpose:** Surface top-5 similar titles for any of 8,790 catalog items
- **Features:** `type + listed_in + director + country + rating`
- **Pre-computation:** Full 8,790 × 8,790 similarity matrix, top-5 indices serialized to `recs_data.json`
- **Evaluation:** Average top-3 cosine similarity of 0.755 across test queries

---

## Design System

| Token | Value |
|-------|-------|
| **Primary Accent** | `#E50914` (Netflix Crimson) |
| **Background** | `#0a0a0c` (near-black) |
| **Glass Cards** | `rgba(22, 22, 28, 0.75)` + `backdrop-filter: blur(12px)` |
| **Typography** | Google Fonts – `Outfit` (300–800) |
| **Transitions** | `cubic-bezier(0.4, 0, 0.2, 1)` — 200–300ms |

---

## How to Run

```bash
cd "Data Science Business Insights/dashboard"
npm install
npm run dev
# → http://localhost:5173
```

---

## Key Findings

- **70% of Netflix's catalog is Movies**, but TV Shows drive disproportionate engagement per title
- **Dramas** (1,599 titles) and **Comedies** (1,210 titles) dominate the genre landscape
- Content production **peaked at 1,146 titles in 2018**, then declined — signaling a quality-over-quantity pivot
- The polynomial model forecasts recovery to **1,666 annual titles by 2026**
- The Random Forest classifier achieves **100% accuracy**, attributable to target leakage in genre/rating metadata (documented as an operational insight)
