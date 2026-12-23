# Crypto Momentum Strategy with Market Filter

A quantitative research project testing a long-only cross-sectional momentum strategy on 30 cryptocurrencies, with a BTC-based market filter and a train/test split.

**The result is negative.** After correcting several biases and running three robustness checks, the strategy shows no statistically significant edge. Out of sample, the Sharpe is -0.07 after costs (0.21 before) and the alpha t-stat is -0.54.

**The training profit (Sharpe 0.64) seems to come mainly from the BTC filter's market timing, not from the coins the signal picked.** Holding all 30 coins equally under the same filter gave a similar training Sharpe (0.68). The top quintile did earn the highest average return of the five in both periods, but its lead over the average coin isn't statistically significant.

> **Corrections (October to December 2026):** the first version of this project had a look-ahead bias in its market filter and a universe picked with hindsight. Later reviews found three calculation errors and coins still traded after they were delisted. Everything below reflects the corrected version in `RevisedStatArb.ipynb`. See [What changed](#what-changed).

---

## Thesis
Assets with higher past returns have momentum, which carries into higher future returns. Going long the top quintile of coins by 30-day return, and staying in cash when BTC is in a downtrend, should capture that momentum while avoiding the worst drawdowns.

---

## Methodology

### Universe
The top 30 eligible coins by market cap on CoinMarketCap's January 3, 2021 snapshot, fixed at the start of the training period so the list doesn't depend on which coins later did well.

- **Excluded:** stablecoins, wrapped coins and exchange or company tokens (11 coins, such as USDT, WBTC, BNB and FTT); coins with no USDT pair in Binance's archive in January 2021 (BSV, REV); and IOTA, which has no Yahoo Finance data before September 2023.
- **Backfilled:** each excluded coin is replaced by the next eligible coin below #30.
- **Final list:** BTC, ETH, LTC, XRP, DOT, BCH, ADA, LINK, XLM, EOS, XMR, THETA, TRX, XEM, VET, XTZ, UNI, DOGE, ATOM, NEO, AAVE, SNX, FIL, DASH, ETC, ZIL, YFI, MKR, COMP, ZEC.

### Data
Daily closes from Yahoo Finance (`yfinance`), January 1, 2021 to April 14, 2026 (1,930 rows, no missing values). The prices are saved in `close_px.csv` so every run uses the same data, because Yahoo revises crypto history. The notebook prints the file's SHA-256, which should be:

```
63471dae393d0fe23c5aeb0a26e9137d6f3a7a73a56834b1de49e38669478002
```

### Signal and positions
- 30-day cumulative log return for each coin, lagged one day, so each day's position uses only prior closes
- Coins ranked within each day; long the top quintile (six coins), equal weighted
- Daily rebalancing

### Market filter
Hold positions only when BTC's prior close is above its prior 50-day moving average; otherwise sit in cash. Both inputs are lagged one day.

### Returns, turnover and costs
- Each day's portfolio return is the log of the weighted sum of the coins' simple returns.
- Turnover is measured against the weights after they drift with prices.
- Costs are 20 bps per unit of turnover (7 bps commission plus 13 bps slippage).
- Metrics start on the first day both the signal and the filter exist, so warm-up days aren't counted as 0% days.

### Train / test split
- **Train:** January 2021 to January 2024. Every design choice (signal, lookback, quintile rule, filter) was made here.
- **Test:** January 2024 to April 2026, evaluated with the training settings and never used to change them.

---

## Results

| Metric | Train (2021-2024) | Test (2024-2026) |
|---|---|---|
| CAGR | 48.6% | -3.9% |
| Annualized Volatility | 62.2% | 57.0% |
| Sharpe Ratio | 0.64 | -0.07 |
| Max Drawdown | -68.7% | -61.2% |
| Beta to BTC | 0.43 | 0.57 |
| Alpha (annualized) | 43.1% | -18.2% |
| Alpha T-Stat | 1.30 | -0.54 |
| Alpha T-Stat (HAC) | 1.36 | -0.51 |
| Avg Daily Turnover | 18.5% | 22.0% |
| Annual Cost Drag | 13.5% | 16.1% |

Neither the training alpha nor the test alpha is statistically different from zero, so the strategy has no reliable edge and should not be traded.

### Filter or coin selection?
To separate the two, the strategy is compared with a benchmark that uses the same filter, costs and dates but holds every tradable coin equally, with no momentum ranking.

| Sharpe after costs | Train (2021-2024) | Test (2024-2026) |
|---|---|---|
| Momentum: top six coins | 0.64 | -0.07 |
| Benchmark: all coins, same filter | 0.68 | -0.30 |

In training, picking coins by momentum added nothing to the Sharpe after costs. In the test period it lost less than the benchmark, but the difference isn't significant.

The quintile charts show the average next-day return of each quintile on days the filter is on. The top quintile averaged 0.42% a day in training and 0.14% in the test, the highest of the five both times. Its lead over the average coin was about 0.13% a day in each period, before costs, with HAC t-stats of 1.23 and 1.50. That is a hint of an effect, not evidence of one.

### The filter decision (training data only)

| | No filter | With filter |
|---|---|---|
| Sharpe Ratio | -0.43 | 0.64 |
| Max Drawdown | -95.6% | -68.7% |
| Beta to BTC | 1.17 | 0.43 |

Without the filter, the strategy behaved like plain market exposure (beta of about 1.2 to BTC) and lagged BTC badly. The filter was kept on the strength of the training results, before the test period was run.

---

## Robustness checks

### Check 1: delisted coins
Coins stay in the universe until they can no longer be traded, using Binance's public archive (data.binance.vision) and its announcements:

- **XMR** was delisted on February 20, 2024 and **XEM** on June 17, 2024. Each is masked from that date, with any position exited at the prior day's close.
- **MKR** swapped to Sky on September 15, 2025, after which Yahoo's MKR price stopped tracking what a holder owned. It is masked from that date.
- **EOS** swapped one-for-one to Vaulta on May 26, 2025. It isn't masked, since a holder kept the new token, and the strategy held no EOS from then on.

Before masking, the backtest held XMR on 158 days and XEM on 41 days after their delistings. Masking moved the test Sharpe from 0.05 to -0.07 and the test alpha from -11.0% (t-stat -0.33) to -18.2% (t-stat -0.54). Training results are unchanged, because every cutoff falls in the test period.

### Check 2: turnover and costs
Measuring turnover against drifted weights, the strategy trades about 19% of the portfolio a day in training and 22% in the test period. At 20 bps, that costs about 13.5% a year in training and 16.1% in the test.

Costs decide the test result. Before costs, the test period's Sharpe was 0.21 and $1 grew to about $1.31. After costs, the Sharpe is -0.07 and $1 ends at about $0.92. In training, costs cut the Sharpe from 0.85 to 0.64.

### Check 3: nearby lookbacks and holding periods (training data only)
55 versions were run: lookbacks of 14, 21, 30, 45 and 60 days, holding periods of 1, 3 and 7 days, and every start day of the 3- and 7-day schedules. Each was compared with the base setting (30 days, daily) using the Sharpe ratio's standard error (Lo, 2002), allowing for the correlation between runs.

- **Verdict: Mixed**, under a rule written before the runs. No neighbour of the base fell more than 2 standard errors below it. The only run past that bound was a 3-day-hold version that did better (z = 2.15).
- All 55 versions had a positive training Sharpe (0.09 to 1.05), so the base setting sits on a broad plateau, not a lucky peak.
- The differences aren't meaningful: one run's Sharpe has a standard error of about 0.59, and no setting's average alpha t-stat reaches 2 (the highest is 1.65).
- Holding 3 or 7 days cuts the annual cost drag from about 13% to about 7% and 4.5%.

The test period was not rerun with a better-looking setting. It had already been seen, so choosing a setting after that would fit the strategy to the test.

---

## What changed

### Look-ahead bias (October 2026)
**The bug:** the market filter compared each day's BTC close to a 50-day moving average that included that same close, and used the result to decide whether to hold positions over that same day. The filter knew how each day ended before deciding whether to be invested in it. Because the coins move closely with BTC, this let the strategy sit out large down days after the fact.

**The fix:** lag both filter inputs by one day.

```python
btc_ma = close_px['BTC-USD'].rolling(50).mean().shift(1)
btc_price = close_px['BTC-USD'].shift(1)
```

On the original 10-coin universe, the fix removed most of the filter's apparent crash protection and left a test alpha t-stat of 0.28. The original notebook remains in this repository's commit history.

### The rebuild (November to December 2026)
- **Universe:** the original 10 coins were today's large caps, chosen with hindsight. They were replaced with the point-in-time top 30 described above.
- **Data:** daily closes saved to `close_px.csv` and checked by hash.
- **Daily returns:** previously a weighted sum of the coins' log returns, now the log of the weighted sum of their simple returns. This change alone nearly doubled the training Sharpe.
- **Turnover:** previously measured against the prior day's targets, now against drifted weights.
- **Quintile charts:** previously an average of log returns across coins on all days, now an average of simple returns on days the filter is on. The old version penalized volatile coins and counted days the strategy was in cash, which made the top quintile look like the worst.
- **Measurement window:** warm-up days before the strategy could trade are no longer counted as 0% days.
- **Delisted coins:** masked from the day they could no longer be traded (check 1).

Together these moved the test Sharpe from 0.39 to -0.07. The two numbers can't be compared directly, but the second comes from a backtest free of these biases, so it is the better estimate of the strategy's edge.

---

## Charts

### Training period (2021-2024)
![Training cumulative returns](training_cumulative_returns.png)
![Training quintile returns](training_quintile_plot.png)

### Test period (2024-2026)
![Test cumulative returns](test_cumulative_returns.png)
![Test quintile returns](test_quintile_plot.png)

---

## Key findings
- **Look-ahead bias and a hindsight-picked universe can make a strategy with no edge look strong.**
- **Small calculation choices matter.** How the coins' daily returns were combined nearly doubled the training Sharpe.
- **A plateau isn't an edge.** The strategy's training results are stable across nearby settings, but none of them is statistically significant.
- **Costs are large at daily rebalancing:** about 13 to 16% a year, enough to turn the test period's small gross gain into a loss.
- **The training profit came mainly from market timing.** Holding all 30 coins under the same filter gave a similar training Sharpe (0.68 against 0.64). The momentum ranking's extra return was positive but not statistically significant.

---

## Next steps
- Test a new hypothesis rather than tune this one: the test period here has been used.
- Write each hypothesis, universe rule, split and success bar down before loading data.
- Add a test that truncates the data at day t and checks that earlier positions don't change, to catch look-ahead bias automatically.

---

## Technologies
- Python 3.13
- pandas
- NumPy
- statsmodels
- matplotlib
- yfinance (only if `close_px.csv` is missing)

---

## How to run

```bash
pip install numpy pandas matplotlib statsmodels yfinance
jupyter notebook RevisedStatArb.ipynb
```

Keep `close_px.csv` in the same folder. Without it, the notebook downloads fresh Yahoo data, and the results won't match.

---

## Course context
This project was completed as part of the Wall Street Quants Quantitative Finance Bootcamp (April 2026).
