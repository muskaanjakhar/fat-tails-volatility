# Fat Tails & Volatility in the S&P 500

Fat tails are a well-known feature of financial markets. This project tests whether they show up in daily S&P 500 returns from 2000 to 2026, whether extreme days cluster in time, and whether a simple volatility-targeting strategy can use these patterns to reduce risk.

**Tools:** Python (pandas, numpy, matplotlib), yfinance

## Key findings
- **Fat tails:** extreme days (more than 3 standard deviations from the mean) happened **5.9× more often** than a normal distribution predicts: 107 vs. about 18 (p < 0.0001).
- **Volatility clustering:** an extreme day is about **15× more likely** right after another extreme day (24.5% vs. 1.6%). The size of daily moves carries over (correlation +0.29), but their direction mostly does not (−0.10).
- **Volatility targeting:** cut annual volatility from **19% to 15%** and max drawdown from **−57% to −50%**, with a slightly higher Sharpe ratio (**0.47 vs. 0.42**), at the cost of lower total return.

![Growth of $1](growth_of_1.png)

## Results

| Metric | Buy-and-hold | Volatility targeting |
|---|---|---|
| Total return | +418% | +386% |
| Annual volatility | 19% | 15% |
| Sharpe ratio | 0.42 | 0.47 |
| Max drawdown | −57% | −50% |

## Approach
1. **Data:** downloaded daily S&P 500 closing prices (2000–2026) and computed daily returns.
2. **Fat tails:** counted extreme days and tested the result with a simulation-based hypothesis test (10,000 simulated normal histories).
3. **Volatility clustering:** measured 21-day rolling volatility, the chance of an extreme day after an extreme day, and day-to-day correlations of returns and absolute returns.
4. **Strategy backtest:** each day, held stocks in proportion to target volatility ÷ the previous day's rolling volatility (capped at 100%), and compared the result to buy-and-hold.

![Fat tails: actual vs. normal returns](fat_tails_histogram.png)

![Rolling volatility](rolling_volatility.png)

## Limitations
- No trading costs or taxes; daily adjustments would reduce the strategy's returns in practice.
- Rolling volatility looks backward, so the strategy cuts risk only after volatility rises, as seen in the 2020 crash.
- The Sharpe ratio ignores the risk-free rate, and the difference between strategies was not tested for statistical significance.

See the notebook for the full list.

## How to run
```
pip install -r requirements.txt
```
Then open `analysis.ipynb` and run all cells.
