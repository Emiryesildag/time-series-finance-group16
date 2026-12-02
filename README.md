# Time Series Applications in Finance — Group 16 (AD 49F)

Code companion to our presentation *Time Series Applications: from classical statistics to machine learning in finance*.
We apply the methods from the slides to Turkish market data: the **USD/TRY** exchange rate and the **BIST 100** index (daily, 2015 – today).

## Questions we ask

| # | Question | Method | Output |
|---|---|---|---|
| 1 | Are prices and returns stationary? | ADF test | `results/adf.csv`, `figures/01_price_vs_returns.png` |
| 2 | Do Turkish returns show the stylized facts? | ACF of returns vs squared returns, kurtosis, 4σ days | `results/stylized_facts.csv`, `figures/02_acf_volatility_clustering.png` |
| 3 | How long does a volatility shock last? | GARCH(1,1) with Student-t shocks, half-life | `results/garch.csv`, `figures/03_garch_volatility.png` |
| 4 | Which VaR model survives the test period? | 99% one-day VaR: static normal vs EWMA vs GARCH-t, out-of-sample break count | `results/var_backtest.csv`, `figures/04_var_backtest.png` |
| 5 | Can we forecast returns? Can we forecast risk? | Same features, linear vs LightGBM, walk-forward split, R² vs baseline | `results/forecast_returns_vs_risk.csv`, `figures/05_returns_vs_risk.png` |
| 6 | Can a foundation model forecast USD/TRY with no training? | Amazon Chronos (zero-shot) vs naive | `results/chronos.csv`, `figures/06_chronos_zero_shot.png` |

## Rules we followed (from the slides)
- **Split by time**: train before 2023-01-01, test from 2023-01-01. No random splits.
- **No look-ahead**: model parameters are estimated on the training period only; every feature uses data up to day *t*.
- **Always beat a baseline**: zero return (random walk) for returns, training mean for risk, last value for Chronos.

## How to run
1. Open `time_series_finance.ipynb` in [Google Colab](https://colab.research.google.com) (File → Upload notebook).
2. Run all cells (Runtime → Run all). Data is downloaded from Yahoo Finance with `yfinance`.
3. Figures appear in `figures/`, tables in `results/`.

Without internet the notebook falls back to bundled S&P 500 data so it still runs.

## Results
Data: daily closes, January 2015 – December 2026. Test period: 2023-01-01 onwards (USD/TRY 1,018 days, BIST 100 977 days).

| | USD/TRY | BIST 100 |
|---|---|---|
| ADF p-value: price / return | 1.000 / 0.000 | 0.966 / 0.000 |
| Excess kurtosis (normal = 0) | 109.6 | 4.6 |
| Days beyond 4σ: actual vs normal | 21 vs 0.2 | 18 vs 0.2 |
| GARCH α + β (persistence) | 1.000 | 0.962 |
| Half-life of a volatility shock | never fades | ≈ 18 trading days |
| 99% VaR break rate (expected 1%): static / EWMA / GARCH-t | 0.10% / 0.98% / 0.39% | 2.46% / 1.54% / 1.13% |
| Best out-of-sample R², return forecast | −1.9% | −0.9% |
| Best out-of-sample R², risk forecast | +63.8% | +11.1% |
| Chronos zero-shot, last 60 days: RMSE vs naive | 0.16 vs 1.38 | – |

**Key findings**
1. Prices are not stationary, returns are; tails are far fatter than normal.
2. With the same features and models, **risk is forecastable but returns are not**.
3. USD/TRY behaves in regimes: GARCH persistence is 1, and VaR models trained on the crisis years are too cautious after 2023.
4. Metrics can mislead: a 70% direction hit rate on USD/TRY comes with a negative R²; Chronos' 80% band covered only 53% of days.

## Requirements
`pip install -r requirements.txt`

## Team
- Emir
- Ceyda

## Use of AI tools
We used AI assistants (Claude) as a support tool, as encouraged in the course: for slide design and layout, drafting slide text, and help writing and debugging the Python code.

The project decisions were ours:
- choosing to test the methods on Turkish market data (USD/TRY and BIST 100) and framing the five research questions,
- the test design (time-based split from 2023, baselines for every model),
- running the analysis in Colab and checking the outputs,
- interpreting the results (USD/TRY regime behaviour, the 70% hit rate vs negative R² trap, Chronos' overconfident bands),
- deciding what to keep, cut and simplify in the final presentation.
