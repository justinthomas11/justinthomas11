# Justin Thomas

Data scientist. I build ML systems end to end, from streaming pipelines to deployed models, and I report every result against a baseline.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/justinthomas11/justinthomas11/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/justinthomas11/justinthomas11/output/github-snake.svg" />
  <img alt="Contribution graph eaten by a snake" src="https://raw.githubusercontent.com/justinthomas11/justinthomas11/output/github-snake.svg" />
</picture>

## Projects

### [Trustworthy chest X-ray VLM](https://github.com/justinthomas11/mts-medical-vlm)

M.Tech dissertation. Radiology report generation with RAG, Grad-CAM and uncertainty, scored by a composite Medical Trustworthiness Score (MTS) on 734 held-out patients.

- MTS 0.301 vs 0.182 for the LLaVA-Med baseline, built up stage by stage
- MAIRA-2: CheXbert micro-F1 0.494 vs 0.309, hallucination rate 0.482 vs 0.848
- Grad-CAM Pointing Game 0.279 vs 0.076 chance on 984 NIH radiologist boxes

`Python` · `PyTorch` · `HuggingFace` · `FAISS` · `MedCPT` · `Kaggle`

### [Dynamic price elasticity and demand forecasting](https://github.com/justinthomas11/dynamic-price-elasticity-forecasting)

Causal, regime-dependent price elasticities on Walmart M5 (6.7M item-store-weeks, 30,490 series), with a FastAPI pricing simulator.

- Instrumented Foods elasticity −1.45 vs −0.28 from naive OLS, which markdowns bias toward zero
- One-week-ahead forecasts at 32.1% WAPE vs 39.6% naive, 80% intervals covering 82.6%
- Week-by-week response after a price change, calibration slope 0.94 on held-out changes

`Python` · `XGBoost` · `Statsmodels` · `FastAPI` · `Vercel`

### [FootballIQ](https://github.com/justinthomas11/footballiq-match-intelligence)

Match outcome predictions from a calibrated XGBoost and Elo blend, with live web scraping and Claude Sonnet writing structured pre-match analysis. Deployed on Streamlit, tracked in MLflow.

`Python` · `XGBoost` · `Anthropic API` · `Streamlit` · `MLflow`

### [Real-time stock market pipeline](https://github.com/justinthomas11/real-time-stock-market-pipeline)

Streaming pipeline for live market data with a bronze, silver and gold ETL on AWS S3, and a Streamlit dashboard tracking 10 stocks on a 15-second refresh.

`Python` · `Apache Kafka` · `PySpark` · `AWS S3` · `Streamlit` · `Plotly`

## Tools

| Area | Tools |
|---|---|
| Languages | Python (pandas, NumPy) · SQL · R |
| ML and modelling | scikit-learn · XGBoost · LightGBM · Statsmodels · MLflow |
| LLMs and retrieval | Claude API · LangChain · RAG · FAISS · HuggingFace |
| Deep learning | PyTorch · TensorFlow |
| Data engineering | Apache Kafka · PySpark · AWS (S3, IAM, SageMaker, EC2) |
| Serving | FastAPI · Docker |
| Visualisation | Tableau · Streamlit · Plotly |
| Databases | PostgreSQL · MySQL |

## Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-3d-contrib/profile-night-green.svg" />
  <source media="(prefers-color-scheme: light)" srcset="profile-3d-contrib/profile-green.svg" />
  <img alt="3D contribution calendar" src="profile-3d-contrib/profile-green.svg" />
</picture>

## Contact

[LinkedIn](https://www.linkedin.com/in/jthom2956) · [Kaggle](https://www.kaggle.com/justinthomas2977) · [Email](mailto:justinsthomas2907@gmail.com)
