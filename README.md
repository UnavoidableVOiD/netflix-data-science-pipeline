<div align="center">

# 📊 Netflix Data Science Internship Project

**A complete end-to-end data science pipeline — from raw CSV to interactive ML-powered dashboard.**

[![Python](https://img.shields.io/badge/Python-3.9-blue?logo=python&logoColor=white)](https://python.org)
[![Vue.js](https://img.shields.io/badge/Vue.js-3-42b883?logo=vue.js&logoColor=white)](https://vuejs.org)
[![Vite](https://img.shields.io/badge/Vite-8-646cff?logo=vite&logoColor=white)](https://vitejs.dev)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.6-orange?logo=scikit-learn&logoColor=white)](https://scikit-learn.org)

</div>

---

## 🗂️ Project Overview

This repository contains a full-stack data science project built on the **Netflix Titles dataset (8,790 entries)**. The project progresses through six structured tasks — from data cleaning all the way to an interactive business intelligence dashboard — demonstrating the complete workflow of a professional data science project.

---

## 📁 Repository Structure

```
DataScience/
│
├── Data Cleaning & Preprocessing/      # Task 1 – Clean raw Netflix dataset
│   ├── data_cleaning.ipynb
│   ├── cleaned_netflix_dataset.csv
│   └── task1_note.md
│
├── Exploratory Data Analysis (EDA)/    # Task 2 – Statistical analysis & visualizations
│   ├── task2.ipynb
│   └── task2_note.md
│
├── Recommendation System Analysis/     # Task 3 – TF-IDF Cosine Similarity engine
│   ├── task_3.ipynb
│   └── task3_note.md
│
├── Trend Prediction Analysis/          # Task 4 – Polynomial Regression ML forecast
│   ├── task_4.ipynb
│   └── task4_note.md
│
├── Machine Learning Classification Model/ # Task 5 – Random Forest / LR Classifier
│   ├── task_5.ipynb
│   └── task5_note.md
│
├── Data Science Business Insights/     # Task 6 – Interactive Vue.js Dashboard
│   ├── task_6.ipynb                    # Python analysis & model export notebook
│   ├── task6_notes.md                  # Technical documentation
│   └── dashboard/                      # Vue 3 + Vite SPA
│       └── src/
│           ├── components/
│           │   ├── DashboardHome.vue
│           │   ├── TrendsForecast.vue
│           │   ├── ContentRecommender.vue
│           │   ├── MLClassifier.vue
│           │   └── StrategicReport.vue
│           └── assets/
│               ├── netflix_data.json
│               ├── recs_data.json
│               └── model_data.json
│
└── data/                               # Raw source data
```

---

## 🚀 Task Breakdown

### Task 1 — Data Cleaning & Preprocessing
- Handled **null values**, standardized date formats, normalized ratings and country fields
- Extracted `year_added`, `month_added`, `duration_num`, `duration_unit`, `primary_genre`
- Output: `cleaned_netflix_dataset.csv` (8,790 rows × 15 columns)

### Task 2 — Exploratory Data Analysis (EDA)
- Distribution analysis across content type, release year, ratings, and geographies
- Correlation matrices, genre frequency plots, and temporal trend visualizations

### Task 3 — Content Recommendation System
- **TF-IDF** vectorization of combined metadata (`type`, `listed_in`, `director`, `country`, `rating`)
- **Cosine Similarity** pairwise matrix (8,790 × 8,790) for similarity ranking
- Average top-3 similarity score of **0.755** across sampled queries

### Task 4 — Trend Prediction Analysis
- Linear vs **Polynomial Regression (Degree 2)** comparison for annual title volume
- Polynomial model: R² **0.797**, RMSE **169.83** — significantly better than linear baseline (R² 0.740)
- 5-year forecast: **1,192 → 1,666 annual titles** through 2026

### Task 5 — ML Classification Model
- Predicted `type` (Movie vs TV Show) using TF-IDF + numerical features
- Compared **Logistic Regression**, **Random Forest**, **Gradient Boosting**
- Random Forest / Gradient Boosting achieved **1.0000 accuracy** (with documented target leakage analysis)

### Task 6 — Data Science Business Insights Dashboard *(Advanced)*
- **Vue 3 + Vite** interactive SPA with 5 views: Overview, Trends, Recommender, Classifier, Strategic Report
- Live **browser-based Logistic Regression inference** using exported model weights in JSON
- Pre-computed TF-IDF recommendations served from `recs_data.json` — zero latency, fully serverless
- Netflix-inspired dark mode UI with glassmorphic cards and SVG-based interactive charts

---

## 🤖 Models & Performance

| Task | Model | Key Metric |
|------|-------|-----------|
| **Trend Forecast** | Polynomial Regression (Degree 2) | R² = 0.797, RMSE = 169.83 |
| **Classification** | Logistic Regression | Accuracy = 0.9983 |
| **Classification** | Random Forest | Accuracy = 1.0000 ⚠️ |
| **Classification** | Gradient Boosting | Accuracy = 1.0000 ⚠️ |
| **Recommendation** | TF-IDF + Cosine Similarity | Avg. Top-3 Similarity = 0.755 |

> ⚠️ Perfect scores reflect **target leakage** — explicit type-indicating tokens (`"TV"`, `"Movies"`) exist in genre/rating metadata strings. Documented as a production deployment consideration.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Data Processing** | Python 3.9, Pandas, NumPy |
| **Machine Learning** | scikit-learn (TF-IDF, Cosine Similarity, LR, RF, GB, Polynomial Features) |
| **Visualization (Notebook)** | Plotly Express, Plotly Graph Objects |
| **Dashboard Frontend** | Vue 3, Vite, Vanilla CSS (Glassmorphism + Dark Mode) |
| **Dataset** | Netflix Titles (Kaggle) — 8,790 entries |

---

## ⚡ Running the Dashboard

```bash
cd "Data Science Business Insights/dashboard"
npm install
npm run dev
# → Open http://localhost:5173
```

---

## 📌 Key Business Insights

- **Content Split:** 70% Movies / 30% TV Shows — but TV Shows drive higher per-title engagement
- **Genre Leaders:** Dramas (1,599), Comedies (1,210), Action & Adventure (859)
- **Production Peak:** 1,146 titles released in 2018 — Netflix's highest-volume year
- **Post-2019 Plateau:** A strategic pivot away from volume toward quality original IP
- **Growth Forecast:** Recovery to **1,666 titles/year** projected by 2026 under current trajectory
- **Top Market:** United States accounts for the highest production volume, but India and South Korea are fastest-growing regional hubs

---

<div align="center">
  <sub>Built as part of a Data Science Internship — End-to-End ML Pipeline & Dashboard Project</sub>
</div>
