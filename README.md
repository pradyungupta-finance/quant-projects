# Cross-Sectional Momentum Backtest

Python backtest of the classic 12-1 momentum strategy (Jegadeesh & Titman, 1993)
on large-cap US stocks, 2010 to present.

## Idea
Each month, rank stocks by their return from 12 months ago to 1 month ago
(skipping the most recent month). Go long the top 20% and short the bottom 20%,
equal-weighted, held for one month.

## Method
- Prices from Yahoo Finance (split and dividend adjusted), resampled to month-end
- Signal and cross-sectional ranks computed with pandas
- Positions lagged one month, so a signal only earns the next month's return (no look-ahead)

## Results
![Equity curve](equity.png)

The long-short strategy lost money over the period, ending below its starting value
after a sharp drop around 2020-2021.

## Limitations
- Survivorship bias: the universe is today's stocks, so failed companies are missing
- No transaction costs or short borrow fees modeled
- One parameter set, no out-of-sample test

## Next steps
Add transaction costs, compare to the Ken French momentum factor, volatility-target the strategy.