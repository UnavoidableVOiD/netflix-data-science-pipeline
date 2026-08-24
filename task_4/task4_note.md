# Task 4: Trend Prediction Analysis

**Objective:** Analyze historical release-year trends and build a predictive forecasting model to project future content expansion.

# Task 4: Trend Prediction Analysis Notes

## 1. Executive Summary
This report analyzes historical content release volumes on Netflix from 2000 to 2021 and details the predictive modeling approaches evaluated to forecast annual catalog additions through 2026. Transitioning from Linear Regression to Polynomial Regression (Degree 2) significantly improved the model's ability to capture non-linear production acceleration.

---

## 2. Historical Trend Highlights

- **Pre-2010:** Minimal original releases (< 200 titles/year).
- **Expansion Phase (2010–2018):** Rapid escalation driven by global streaming adoption, reaching historical peaks in **2018 (1,147 titles)** and **2019 (1,032 titles)**.
- **Plateau & Correction Phase (2020–2021):** Production slowdown and strategic shift away from sheer volume toward original IP consolidation and curated quality.

---

## 3. Predictive Model Comparison

Linear regression assumes a constant rate of growth, underfitting the steep 2010–2018 growth curve and outputting negative release counts prior to 2004. Incorporating non-linear features via Polynomial Regression (Degree 2) resolved baseline distortions and boosted accuracy.

### Model Performance Summary

| Metric / Model Feature | Baseline Linear Regression | Polynomial Regression (Degree 2) |
| **Model Architecture** | OLS Linear Fit | $y = \beta_0 + \beta_1 x + \beta_2 x^2$ |
| **$R^2$ Score** | `0.740` | **`0.797`** |
| **Root Mean Squared Error (RMSE)** | `191.99 titles` | **`169.83 titles`** |
| **Baseline Accuracy** | Distorted (underfits inflection) | Accurate (captures trajectory curve) |

---

## 4. 5-Year Growth Projections (2022–2026)

| Forecast Year | Linear Projection (Baseline) | Polynomial Projection (Degree 2) | Trajectory Status |
| **2022** | 963 titles | **1,192 titles** | Accelerated Content Recovery |
| **2023** | 1,014 titles | **1,303 titles** | Sustained Catalog Expansion |
| **2024** | 1,065 titles | **1,419 titles** | High-Volume Streaming Strategy |
| **2025** | 1,116 titles | **1,540 titles** | High-Volume Streaming Strategy |
| **2026** | 1,167 titles | **1,666 titles** | Upper-Bound Growth Projection |

---

## 5. Strategic Takeaways & Limitations

- **Curvature Superiority:** Polynomial degree 2 reduces variance and yields a cleaner fit across both the early 2000s baseline and the late 2010s boom.
- **Market Realities:** While the polynomial model forecasts growth up to ~1,666 titles/year by 2026, real-world constraints (content saturation, budget capping, and post-2020 production pauses) suggest the platform will likely plateau near 1,200–1,400 releases rather than maintaining unconstrained exponential acceleration.

---
