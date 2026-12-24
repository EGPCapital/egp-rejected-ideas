# Rejected idea #11: Ensemble trend-following on US equities (SPY)

A RealTest script that tests the ensemble trend-following approach described by Nathan Faber of Newfound Research: blend three ways of measuring trend (time-series momentum, price minus moving average, and exponentially weighted moving average), each with lookbacks from 4 to 16 months, and hold SPY at a weight equal to the share of those models that are long, with the rest in T-bills.

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.

All results below are SIMULATED backtests, not live trading, and are not a recommendation to buy or sell anything. Past performance is not a reliable indicator of future performance. Results will differ with other data vendors, universes, date ranges or cost assumptions.

## Files

- `RejectedIdea11.rts` - the RealTest script.
- `README.md` - this file.

## The idea

Faber ("Tightening the Uncertain Payout of Trend-Following", Newfound Research, 28 January 2019) notes that a single trend-following rule depends on one way of measuring the trend and one lookback length, so its results are sensitive to those choices. The note calls this model specification risk, and suggests blending many versions instead of picking one.

The rule tested here, on the last trading day of each month, using month-end closes:

1. Time-series momentum: for each lookback L from 4 to 16 months, the model is long SPY if SPY's total return over the last L months is positive, and otherwise holds T-bills.
2. Price minus moving average: for each L from 4 to 16 months, the model is long SPY if the month-end close is above the average of the last L month-end closes (this month included), and otherwise holds T-bills.
3. Exponentially weighted moving average: for each L from 4 to 16 months, the model is long SPY if the month-end close is above an EWMA of month-end closes with span L, and otherwise holds T-bills.

That is 39 models. The portfolio holds SPY at a weight equal to the share of the models that are long, and BIL (1-3 month Treasury bills) for the rest.

The source leaves some choices open, so the script makes these:

- Month-end closes are used for all three measures, matching the monthly rebalance.
- The EWMA span is set equal to the lookback L in months, with smoothing factor 2 / (L + 1).
- T-bills are held through BIL.
- Fills at the next day's open after the month-end signal, rather than at the month-end close.
- Positions are resized to their target weights each month, trading only the differences.

## Data

- Norgate Data US ETFs, daily bars, TotalReturn adjustment (dividends reinvested), plus the Fed Funds effective rate (%FFYE).
- USD account of USD 1,000,000, compounded. Idle cash earns Fed Funds minus 0.5%.
- The script imports from 1993-01-29 so the moving averages and EWMAs are established before the test starts on 1 June 2007, the first trading day after BIL's first month-end (BIL listed 30 May 2007).

## Costs

Interactive Brokers fixed pricing for US stocks and ETFs:

- Commission is USD 0.005 per share, minimum USD 1, maximum 1% of trade value, per fill.
- Slippage is 0.05% of the fill price per fill.

## Switch

| Parameter | Values | Effect |
|---|---|---|
| blend | 1 (default), 2, 3 or 4 | 1 = composite of all three trend measures (39 models), 2 = time-series momentum ensemble, 3 = moving-average ensemble, 4 = EWMA ensemble |
| costOn | 1 (default) or 0 | 1 = net of costs, 0 = before costs |
| commMult | 1 (default) or 2 | 2 = doubled commission |

## Expected results (SIMULATED)

All figures below are SIMULATED from RealTest over 1 June 2007 to 23 December 2026 (USD 1,000,000 starting equity, compounded; Sharpe is net of the Fed Funds risk-free rate %FFYE). NetProfit, ROR, MaxDD, MAR, Sharpe and Trades are from RealTest's summary rows. Volatility is the annualised standard deviation of RealTest's daily equity returns, because the summary export did not include it. The SPY row is taken from the SPY buy-and-hold equity curve in the same test.

| Variant | NetProfit | ROR | MaxDD | MAR | Sharpe | Volatility | Trades |
|---|---|---|---|---|---|---|---|
| Ensemble trend, composite of 39 models (default) | $3,632,206 | 8.15% | -22.47% | 0.36 | 0.56 | 12.66% | 220 |
| Time-series momentum ensemble (blend=2) | $3,898,650 | 8.46% | -32.03% | 0.26 | 0.54 | 13.95% | 176 |
| Moving-average ensemble (blend=3) | $3,636,396 | 8.15% | -19.03% | 0.43 | 0.58 | 12.15% | 166 |
| EWMA ensemble (blend=4) | $3,307,609 | 7.75% | -22.10% | 0.35 | 0.53 | 12.73% | 132 |
| Composite, before costs (costOn=0) | $3,771,115 | 8.31% | -22.42% | 0.37 | 0.57 | 12.66% | 219 |
| Composite, commission doubled (commMult=2) | $3,619,497 | 8.13% | -22.47% | 0.36 | 0.56 | 12.66% | 218 |
| SPY buy and hold (benchmark) | $5,857,808 | 10.34% | -55.38% | | | 19.78% | |

By sub-period (SIMULATED daily equity, return a year / max drawdown):

- Jun 2007 - Dec 2009: composite 1.22% / -13.38%, against SPY -9.71% / -55.38%.
- 2010 - 2019: composite 8.48% / -17.57%, against SPY 13.30% / -19.38%.
- 2020 - Dec 2026: composite 9.98% / -22.47%, against SPY 14.02% / -33.76%.

## What the test shows

- The ensemble reduced risk compared with holding SPY. Its volatility was 12.66%, against 19.78% for SPY, and its max drawdown was -22.47%, against -55.38%. The composite's Sharpe ratio was 0.56.
- From the SPY peak on 9 October 2007 to the low on 9 March 2009, the composite lost 11.65%, while SPY lost 54.96%. In the February-March 2020 sell-off (19 February to 23 March 2020) the composite lost 22.10%, against 33.44% for SPY. In 2022 the composite lost 16.20%, against 18.40% for SPY.
- The return was lower than simply holding SPY: 8.15% a year against 10.34%. The three component ensembles were similar: the time-series momentum ensemble returned 8.46% a year with a max drawdown of -32.03%, the moving-average ensemble 8.15% with -19.03%, and the EWMA ensemble 7.75% with -22.10%.
- The composite's max drawdown of -22.47% occurred in the February-March 2020 sell-off, a fast decline that monthly trend signals did not fully avoid.
- Costs are small with monthly resizing (about 0.16 percentage points a year: 8.31% before costs against 8.15% after).

## Our view

Ensemble trend-following is a sensible way to use trend signals, because spreading the decision across several measures and lookbacks reduces the dependence on any one specification. In this test it did what the note describes on risk: volatility and maximum drawdown were well below simply holding SPY, and it held up much better through the 2008 bear market. For our purposes, though, its simulated return was lower than holding SPY, and it does not add value within our strategy set for The Aggressive Fund. It is an interesting idea that may help many systematic traders, but we feel our Genesis algorithm achieves the intended risk/return objectives more comprehensively.

## To run

Requires RealTest and a Norgate Data US stocks/ETF subscription (with Norgate Data Updater running). Open `RejectedIdea11.rts`, run Import (creates `RejectedIdea11.rtd`), then run Test. Never run it with `-orders`.

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.
