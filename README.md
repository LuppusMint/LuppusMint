# Manuel Guerrero

**Data Analyst · Applied Data Scientist · Quantitative Modeling**  
Bogotá, Colombia · [Portfolio Website](https://luppusmint.github.io/) · [LinkedIn](https://www.linkedin.com/in/manuel-guerrero-data/) · [guerrero.manuel.dev@gmail.com](mailto:guerrero.manuel.dev@gmail.com)

---

## Methodological Focus

I build reproducible, leakage-free analytical systems engineered for bounded CPU compute (**Python**, **DuckDB**, **Apache Parquet**, **PostgreSQL**, **SQL**). My work centers on econometric identification, chronological and spatially blocked validation, probability calibration, distribution-free conformal uncertainty, inverse-propensity debiasing, and Bayesian cost-sensitive decision optimization.

---

## Verified Quantitative & Machine Learning Portfolio

| Repository | Problem Domain & Methodology | Verified Outcome | Artifacts |
| :--- | :--- | :--- | :--- |
| **[global-trade-analysis](https://github.com/LuppusMint/global-trade-analysis)** | World Bank API v2 (`217` economies, `1990–2025`, `68,408` rows); DuckDB/Parquet unit contracts, Hamed-Rao MK + BH FDR, TWFE panel econometrics (Arellano SEs), log-scale rolling-origin CV (`405` forecasts/model). | `139/162` sovereigns (`85.8%`) trend-significant ($q < 0.05$); TWFE tariff effect attenuates to $\beta = -0.0634$ ($p = 0.161$); `DampedHolt` `sMAPE = 8.66%`; `11/11` unseen `2025` inside 95% PIs. | [Live Atlas](https://luppusmint.github.io/global-trade-analysis/) · [Docs](https://github.com/LuppusMint/global-trade-analysis/tree/master/docs) |
| **[credit-card-fraud-detection](https://github.com/LuppusMint/credit-card-fraud-detection)** | Chronological ULB audit (`284,807 -> 283,726` unique txns), Dal Pozzolo prior shift + OOF Platt scaling, transaction-level Bayes EUR thresholds $\tau^*(A_i)$; Kaggle S6E11 (`699,960` rows, `3,769` teams) 7-model L2 rank ensemble. | ULB holdout `0.80327` PR-AUC, `0.00016` OOF ECE, **`+26.2%` (`+EUR 1,175.17`)** net savings ($p = 5.23 \times 10^{-4}$); Kaggle S6E11 `0.94601` Private LB (`+808` ranks). | [Live Simulator](https://luppusmint.github.io/credit-card-fraud-detection/) · [Docs](https://github.com/LuppusMint/credit-card-fraud-detection/tree/main/docs) |
| **[endoscopic-image-classification](https://github.com/LuppusMint/endoscopic-image-classification)** | Forensic audit (`4,006` GI frames) exposing resolution confounding ($V=0.2141$, $100\%$ `Polyp Normal` at `549x510`) and `62/74` dHash fold leakage; FOV cropping + `StratifiedGroupKFold` fusion, Randomized APS conformal sets, Bayes cost triage, cohort Grad-CAM. | Multimodal ensemble **`0.8463` Macro-F1**, **`0.0272` ECE-15**, `0.0457` AURC; APS `94.01%` coverage (`1.384` set size at $\alpha=0.10$); Bayes triage cuts cost **`-45.3%`** (`95.76%` polyp recall); Ley 1581 privacy compliance. | [Repository](https://github.com/LuppusMint/endoscopic-image-classification) · [Docs](https://github.com/LuppusMint/endoscopic-image-classification/tree/main/docs) |
| **[movie-recommendation-system](https://github.com/LuppusMint/movie-recommendation-system)** | MovieLens `ml-latest` (`33.8M` ratings, `86,537` items) under strict `< 2022 -> 2022–2023` temporal split (`15,217` items, zero negative sampling): out-of-core DuckDB/CSR, Time-Weighted `EASE_R`, `IPS-NDCG@10` debiasing, Pareto reranking. | Random holdout inflated `EASE_R` by **`+159.85%`**; Simplex Hybrid achieves **`0.19550` `NDCG@10`** (`p_Holm <= 1.59e-3`); `SpectralPureSVD` lifts catalog coverage `2.60x` (`21.60%`); cold-start fold-in `0.36067` `NDCG@10`. | [Live Workbench](https://luppusmint.github.io/movie-recommendation-system/) · [Docs](https://github.com/LuppusMint/movie-recommendation-system/tree/main/docs) |
| **[NASA-SpaceApps-2026](https://github.com/LuppusMint/NASA-SpaceApps-2026)** | Cross-sensor MODIS C6.1 & VIIRS S-NPP/NOAA-20/21 harmonization over `85,002,288` (`75,556,207` clean) South America detections (`2000–2026`); `200 km` spatial folds, Hurdle Tweedie + covariate shift, hierarchical reconciliation, offline WSGI app. | Reduces constellation-relay step discontinuity **`|delta_step|` by `92.84%`** (`2.1892 -> 0.1567`); `R^2 = 0.8512` (SREHI) / `0.8018` (FRP); hierarchical conservation `< 6e-11`; `< 1 ms` warm DuckDB queries. | [Repository](https://github.com/LuppusMint/NASA-SpaceApps-2026) · [Docs](https://github.com/LuppusMint/NASA-SpaceApps-2026/tree/main/docs) |

*Mobile Engineering:* **[mind-up](https://github.com/LuppusMint/mind-up)** — Cross-platform Flutter & Dart peer-tutoring application backed by relational SQLite persistence (`sqflite`), dual student/tutor scheduling workflows, session booking, reviews, and local messaging.

---

## Core Technical Stack

| Layer | Technologies & Methods |
| :--- | :--- |
| **Data & Query Engineering** | Python, SQL, DuckDB, PostgreSQL, MySQL, Polars, Apache Parquet, pandas, NumPy, SciPy |
| **Statistical & ML Modeling** | LightGBM, XGBoost, CatBoost, PyTorch, scikit-learn, statsmodels, Panel Econometrics (TWFE), Time-Series Forecasting, Optuna |
| **Uncertainty, Causal & Decision Science** | Probability Calibration (Platt / Temperature / Vector / Dal Pozzolo), Split Conformal Prediction (LAC & APS), Bayesian Minimum-Risk Triage, Inverse-Propensity Debiasing, TreeSHAP, Stratified Bootstrap & Paired Testing |
| **Software & Reproducibility** | Git, GitHub Actions (CI/CD), pytest, ruff, Docker, uv, Matplotlib, Plotly, LaTeX |
