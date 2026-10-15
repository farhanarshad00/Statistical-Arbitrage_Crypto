# Crypto Momentum Strategy with Market Filter

A quantitative research project implementing a long-only momentum strategy on 10 large-cap cryptocurrencies, with a BTC-based market filter and train/test validation.

> **Correction (October 2026):** the original version of this project had a look-ahead bias in its market filter. The results below are the corrected ones. After the fix, the strategy shows no statistically significant out-of-sample alpha. See [Look-Ahead Bias Correction](#look-ahead-bias-correction).

---

## Thesis
Assets with higher past returns have momentum which translates into higher future returns. By going long the top quintile of performers over a 30-day lookback window and filtering out bear market periods, the strategy aims to capture persistent momentum while avoiding catastrophic drawdowns.

---

## Methodology

### Universe
10 cryptocurrencies by current market cap: BTC, ETH, XRP, SOL, BNB, DOGE, ADA, TRX, AVAX, LINK (selected with hindsight; see [Limitations](#limitations-and-next-steps))

### Signal
- Compute 30-day cumulative log return for each asset daily
- Rank assets by signal strength using percentile ranking
- Go long top quintile (2 assets) — equal weighted
- Signals are lagged one day, so each day's position uses only prior closes

### Market Filter
- Only trade when BTC's prior close is above its prior 50-day moving average
- Sit in cash otherwise
- Both the BTC price and its moving average are lagged one day (see the correction below)

### Train / Test Split
- **Train:** January 2021 — January 2024 (3 years)
- **Test:** January 2024 — April 2026 (2 years, never seen during development)

### Execution Costs
- Commission: 7 bps
- Slippage: 13 bps
- Total: 20 bps per trade

---

## Results (corrected)

| Metric | Train (2021-2024) | Test (2024-2026) |
|---|---|---|
| Annualized Return | 66.5% | 22.5% |
| Annualized Volatility | 66.4% | 58.1% |
| Sharpe Ratio | 1.00 | 0.39 |
| Max Drawdown | -69.4% | -59.2% |
| Beta | 0.36 | 0.57 |
| Alpha | 61.6% | 9.5% |
| Alpha T-Stat | 1.71 | 0.28 |

Out of sample, alpha relative to BTC is not statistically significant (t-stat 0.28), so after correcting the bias this strategy does not show a reliable edge.

---

## Look-Ahead Bias Correction

**The bug:** the market filter compared each day's BTC close to a 50-day moving average that included that same close, and used the result to decide whether to hold positions over that same day's return. In other words, the filter knew how each day ended before deciding whether to be invested in it. Because the 10 coins move closely with BTC, this let the strategy sit out large down days and capture large up days after the fact.

**The fix:** lag both filter inputs by one day, so the decision for each day uses only information available at the prior close.

```python
btc_ma = close_px['BTC-USD'].rolling(50).mean().shift(1)
btc_price = close_px['BTC-USD'].shift(1)
```

**Impact** (everything else unchanged: same universe, signal, costs, and dates):

| Metric | Original (with bias) | Corrected |
|---|---|---|
| Train Sharpe | 2.41 | 1.00 |
| Train Max Drawdown | -22.0% | -69.4% |
| Train Alpha T-Stat | 4.32 | 1.71 |
| Test Sharpe | 1.88 | 0.39 |
| Test Annualized Return | 104.2% | 22.5% |
| Test Max Drawdown | -26.7% | -59.2% |
| Test Alpha T-Stat | 2.85 | 0.28 |

The drawdown changed most: nearly all of the filter's apparent crash protection came from seeing same-day closes. The original notebook remains in this repository's commit history.

---

## Charts (corrected)

### Training Period (2021-2024)
![Training Cumulative Returns](training_cumulative_returns.png)
![Training Quintile Plot](training_quintile_plot.png)

### Test Period (2024-2026)
![Test Cumulative Returns](test_cumulative_returns.png)
![Test Quintile Plot](test_quintile_plot.png)

---

## Key Findings

- **Results that look too good deserve an audit** — a single missing one-day lag turned a weak strategy into an apparently excellent one, and the drawdown figure was the most distorted
- **The quintile ordering points the right way** — the top quintile has the highest average next-day return in both periods, but this pooled, pre-cost average over a hindsight-selected universe does not translate into significant alpha after costs
- **The corrected filter still reduces training drawdown**, but the strategy remains exposed to deep losses (-69% train, -59% test)
- **Out-of-sample alpha is not significant**, so the strategy should not be traded as is

---

## Limitations and Next Steps
- **Survivorship bias:** the universe is today's large caps, chosen with hindsight. A point-in-time universe (e.g., the top 20–30 coins by market cap at the start of 2021, including coins that later collapsed or were delisted) is the next fix.
- **Filter value:** re-test the momentum signal with and without the corrected filter on the point-in-time universe.
- **Discipline:** make every design choice on the training period only, and evaluate the test period once.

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
jupyter notebook StatArb.ipynb
```

---

## Course Context
This project was completed as part of the Wall Street Quants Quantitative Finance Bootcamp (April 2026).
