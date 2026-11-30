# Hi, I'm Justin

Data scientist who loves building ML systems end to end, from streaming pipelines to deployed models, and the technical rabbit holes along the way. Away from the keyboard it's football and music, which is how a football match predictor ended up on this page.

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

### [Hurdle: does it beat your FD after tax?](https://github.com/justinthomas11/hurdle-invest)

A decision tool for one question: put money into this for N years, and will you end up ahead of a guaranteed fixed deposit after taxes and costs? Takes anything with a price history (stocks, ETFs, gold, crypto, or a CSV) and returns a verdict, a confidence, a range of outcomes and a maximum position size. Indian, US and cross-border tax rules are built in, including PFIC treatment for US citizens living in India.

- Expected returns shrink noisy history toward a long-run average for each asset class
- Confidence comes from walk-forward re-forecasts, scored on years the model never trained on
- Calibration audit across 24 assets, including GE, Yes Bank and Suzlon: 3,642 past forecasts, 14% more accurate than the historical base rate
- Position size is half-Kelly, capped at 10% for single stocks, 5% for crypto

`Python` · `FastAPI` · `scikit-learn` · `React` · `TypeScript` · `Recharts` · `yfinance`

## Tools

| Area | Tools |
|---|---|
| Languages | Python (pandas, NumPy) · SQL · R |
| ML and modelling | scikit-learn · XGBoost · LightGBM · Statsmodels · MLflow |
| LLMs and retrieval | Claude API · LangChain · RAG · FAISS · HuggingFace |
| Deep learning | PyTorch · TensorFlow |
| Data engineering | Apache Kafka · PySpark · AWS (S3, IAM, SageMaker, EC2) |
| Serving | FastAPI · Docker · React · TypeScript |
| Visualisation | Tableau · Streamlit · Plotly |
| Databases | PostgreSQL · MySQL |

## Activity

![My contribution graph as a space shooter game](space-shooter.gif)

## Contact

[LinkedIn](https://www.linkedin.com/in/jthom2956) · [Kaggle](https://www.kaggle.com/justinthomas2977) · [Email](mailto:justinsthomas2907@gmail.com)
