# Rejected idea #13: Lethargic Asset Allocation (LAA)

A RealTest script that tests Lethargic Asset Allocation as described by Wouter J. Keller: a mostly static portfolio of US large-cap value, gold and intermediate Treasuries, with one quarter that holds the Nasdaq 100 and moves to short-term Treasuries only when unemployment is rising and the S&P 500 is below its 10-month average.

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.

All results below are SIMULATED backtests, not live trading, and are not a recommendation to buy or sell anything. Past performance is not a reliable indicator of future performance. Results will differ with other data vendors, universes, date ranges or cost assumptions.

## Files

- `RejectedIdea13.rts` - the RealTest script.
- `README.md` - this file.

## The idea

Keller ("Growth-Trend Timing and 60-40 Variations: Lethargic Asset Allocation (LAA)", 2019) starts from a Permanent Portfolio shape and adds a single timing rule, Growth-Trend Timing from Philosophical Economics. The deep bear markets have mostly come with recessions, and recessions show up in the unemployment rate, so the rule steps aside only when the economy and the market both look weak.

Three quarters of the portfolio is always held: 25% IWD (US large-cap value), 25% GLD (gold) and 25% IEF (intermediate Treasuries).

The last quarter, on the last trading day of each month:

1. Unemployment is rising if the latest published US unemployment rate is above its average over the last 12 monthly readings. The rate for a month is published early in the following month, so the latest reading available at a month-end is the one for the previous month.
2. The market is falling if the SPY month-end close is below its average of the last 10 month-end closes.
3. If both are true, the quarter holds SHY (short-term Treasuries) for the next month. Otherwise it holds QQQ (Nasdaq 100).

The portfolio is reset to 25% each at every month-end. Orders are filled at the next day's open.

The source leaves some choices open, so the script makes these:

- The unemployment rate is the revised series as Norgate stores it, not the figure first published.
- Norgate dates each monthly unemployment reading inside the month it describes, before that reading is released. The script therefore uses the previous month-end sample, which is the latest reading already published.
- The portfolio is rebalanced to 25% each every month, as in the author's test.
- Fills are at the next open after the month-end signal.

## Data

- Norgate Data US ETFs, daily bars, TotalReturn adjustment (dividends reinvested), the US unemployment rate (#UNEMP) from Norgate's economic data, and the Fed Funds effective rate (%FFYE).
- USD account of USD 1,000,000, compounded. Idle cash earns Fed Funds minus 0.5%.
- The script imports from 2 January 2003 so the lagged unemployment history is available. The test starts on 1 September 2005, the first trading day after the first month-end at which GLD (listed November 2004) and the signals are available.

## Costs

Interactive Brokers fixed pricing for US stocks and ETFs:

- Commission is USD 0.005 per share, minimum USD 1, maximum 1% of trade value, per fill.
- Slippage is 0.05% of the fill price per fill.

## Switch

| Parameter | Values | Effect |
|---|---|---|
| mode | 1 (default), 2 or 3 | 1 = LAA as published, 2 = static control (the tactical quarter always holds QQQ), 3 = reversed signal control (the tactical quarter holds SHY unless both conditions are true) |
| costOn | 1 (default) or 0 | 1 = net of costs, 0 = before costs |
| commMult | 1 (default) or 2 | 2 = doubled commission |

## Expected results (SIMULATED)

All figures below are SIMULATED from RealTest over 1 September 2005 to 24 December 2026 (USD 1,000,000 starting equity, compounded; Sharpe and Sortino are net of the Fed Funds risk-free rate %FFYE). NetProfit, ROR, MaxDD, MAR, Sharpe, Volatility, Sortino and Trades are from RealTest's summary rows. The SPY row is from a buy-and-hold run of SPY over the same dates.

| Variant | NetProfit | ROR | MaxDD | MAR | Sharpe | Volatility | Sortino | Trades |
|---|---|---|---|---|---|---|---|---|
| LAA as published (default) | $6,597,668 | 9.97% | -19.72% | 0.51 | 0.82 | 9.98% | 1.62 | 995 |
| Static control, tactical quarter always QQQ (mode=2) | $6,553,532 | 9.94% | -28.38% | 0.35 | 0.76 | 10.83% | 1.50 | 1013 |
| Reversed signal control (mode=3) | $2,724,708 | 6.35% | -28.38% | 0.22 | 0.57 | 8.16% | 1.27 | 990 |
| LAA before costs (costOn=0) | $6,654,582 | 10.01% | -19.70% | 0.51 | 0.82 | 9.98% | 1.62 | 996 |
| SPY buy and hold (benchmark) | $7,929,726 | 10.82% | -55.16% | 0.20 | 0.54 | 19.11% | 0.99 | 1 |

By sub-period (SIMULATED daily equity, return a year / max drawdown):

- Sep 2005 - Dec 2009: LAA 10.60% / -15.89%, against SPY -0.04% / -55.16%.
- 2010 - 2019: LAA 9.38% / -9.20%, against SPY 13.26% / -19.34%.
- 2020 - Dec 2026: LAA 10.10% / -19.72%, against SPY 14.13% / -33.71%.

## What the test shows

- LAA earned 9.97% a year, a little less than SPY's 10.82%, with about half the volatility (9.98% against 19.11%) and a much smaller maximum drawdown (-19.72% against -55.16%). Its Sharpe ratio was 0.82, against 0.54 for SPY, and its Sortino ratio was 1.62, against 0.99.
- The timing rule mainly reduced drawdowns. The same portfolio with the tactical quarter always in QQQ returned 9.94% a year, almost the same, but its maximum drawdown was -28.38%.
- The signal worked in the direction the rule intends. Reversing it cut the return to 6.35% a year, with a maximum drawdown of -28.38%. The tactical quarter held SHY in 28 of 255 months (about 11%).
- From the close on 8 October 2007 to 9 March 2009, LAA lost 9.24%, while SPY lost 54.73%. In the February-March 2020 sell-off (close on 18 February to 23 March 2020) LAA lost 16.48%, against 33.39% for SPY. In 2022 LAA lost 14.27%, against 18.17% for SPY.
- Costs were small: 10.01% a year before costs and 9.97% after.

## Our view

Lethargic Asset Allocation is a straightforward way to hold a diversified portfolio whose target allocations change infrequently. In this test it kept a return close to SPY's with much smaller drawdowns, and the unemployment and trend rule did reduce those drawdowns. For our purposes, though, its simulated return was below holding SPY and well short of the return profile The Aggressive Fund seeks, and it does not add value within our strategy set. It is an interesting idea that may help many systematic traders, but we feel our Genesis approach achieves the intended risk/return objectives more comprehensively.

## To run

Requires RealTest and a Norgate Data US stocks/ETF subscription that includes Norgate's economic data (with Norgate Data Updater running). Open `RejectedIdea13.rts`, run Import (creates `RejectedIdea13.rtd`), then run Test. Never run it with `-orders`.

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.
