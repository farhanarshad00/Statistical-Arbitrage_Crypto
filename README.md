# Crypto Momentum Strategy with Market Filter

A quantitative research project implementing a long-only momentum strategy on the top 10 cryptocurrencies by market cap, with a BTC-based market filter and rigorous train/test validation.

---

## Thesis
Assets with higher past returns have momentum which translates into higher future returns. By going long the top quintile of performers over a 30-day lookback window and filtering out bear market periods, the strategy aims to capture persistent momentum while avoiding catastrophic drawdowns.

---

## Methodology

### Universe
10 major cryptocurrencies by market cap: BTC, ETH, XRP, SOL, BNB, DOGE, ADA, TRX, AVAX, LINK

### Signal
- Compute 30-day cumulative log return for each asset daily
- Rank assets by signal strength using percentile ranking
- Go long top quintile (2 assets) — equal weighted

### Market Filter
- Only trade when BTC price is above its 50-day moving average
- Sit in cash during bear market periods
- This single addition improved train Sharpe from 0.73 to 2.41 and reduced max drawdown from 97.7% to 22%

### Train / Test Split
- **Train:** January 2021 — January 2024 (3 years)
- **Test:** January 2024 — April 2026 (2 years, never seen during development)

### Execution Costs
- Commission: 7 bps
- Slippage: 13 bps
- Total: 20 bps per trade

---

## Results

| Metric | Train (2021-2024) | Test (2024-2026) |
|---|---|---|
| Annualized Return | 158.5% | 104.2% |
| Annualized Volatility | 65.7% | 55.4% |
| Sharpe Ratio | 2.41 | 1.88 |
| Max Drawdown | -22.0% | -26.7% |
| Beta | 0.35 | 0.53 |
| Alpha | 153.7% | 92.1% |
| Alpha T-Stat | 4.32 | 2.85 |

The strategy maintains statistically significant alpha (t-stat > 2.0) in both the training and test periods, confirming that the momentum signal captures a genuine and persistent market inefficiency rather than a data artifact.

---

## Charts

### Training Period (2021-2024)
![Training Cumulative Returns](training_cumulative_returns.png)
![Training Quintile Plot](training_quintile_plot.png)

### Test Period (2024-2026)
![Test Cumulative Returns](test_cumulative_returns.png)
![Test Quintile Plot](test_quintile_plot.png)

---

## Key Findings

- **Momentum works** — the quintile plot shows a clear monotonic relationship between past 30-day return and next-day forward return in both train and test periods
- **The market filter is critical** — without it, the strategy loses 97.7% during the May 2021 crash. With it, max drawdown is contained to 22%
- **Out-of-sample results hold** — Sharpe of 1.88 and alpha t-stat of 2.85 on unseen test data confirms the strategy is not overfit
- **Execution costs are manageable** — 20 bps all-in costs reduce returns but do not eliminate the edge

---

## Technologies
- Python 3.13
- pandas
- NumPy
- yfinance
- matplotlib
- statsmodels

---

## How to Run

```bash
pip install yfinance numpy pandas matplotlib statsmodels
jupyter notebook ProjectDraft3.ipynb
```

---

## Course Context
This project was completed as part of the Wall Street Quants Quantitative Finance Bootcamp (April 2026).
