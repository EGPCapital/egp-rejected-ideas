# Rejected idea #3: Meb Faber's GTAA 10-month moving-average timing model

A RealTest script that tests the tactical asset allocation timing model from Meb Faber's paper "A Quantitative Approach to Tactical Asset Allocation" (2007, updated 2013), using US-listed ETFs.

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.

All results below are SIMULATED backtests, not live trading, and are not a recommendation to buy or sell anything. Past performance is not a reliable indicator of future performance. Results will differ with other data vendors, ETF choices, date ranges or cost assumptions.

## Files

- `RejectedIdea3.rts` - the RealTest script.
- `README.md` - this file.

## The idea

Faber splits a portfolio into fixed slices, one per asset class. At each month-end, every asset whose month-end close is above its 10-month simple moving average keeps its slice. Any asset below its average has its slice moved to T-bills until it closes back above. The paper uses total-return indexes and 90-day T-bills, and reports that the rule keeps returns close to buy-and-hold with much lower volatility and drawdown.

In this script:

- The 10-month average is the average of the last 10 month-end closes, this month included.
- Signals are taken on the last trading day of the month. Orders fill at the next day's open, because a fill at the signal close (the paper's assumption) cannot be traded from end-of-day data.
- Every slice is reset to its target weight each month. The T-bill slice is held in BIL.

## Assets

| Version | Assets and weights |
|---|---|
| 5 assets (default) | 20% each: VTI (US stocks), EFA (foreign developed stocks), IEF (US 10-year Treasuries), VNQ (US REITs), GSG (commodities, S&P GSCI) |
| 13 assets | 5% each: IWD, PDP, IWN, XSMO, IEF, BWX, LQD, TLT; 10% each: EFA, EEM, GSG, GLD; 20%: VNQ |

Cash in both versions is BIL (1-3 month T-bills). The ETFs are proxies for the indexes in the paper. US small-cap momentum uses XSMO and US large-cap momentum uses PDP.

## Data

- Norgate Data US ETFs, daily bars, total-return adjusted (dividends reinvested).
- USD account of USD 1,000,000, compounded.
- The 5-asset test starts at the 2007-05-31 signal, because GSG and BIL are the youngest ETFs.
- The 13-asset test starts at the 2008-07-31 signal (BWX is the youngest). To run it, set StartDate to 2008-07-31 and assets to 13.
- Data runs to 2026-11-27.

## Costs

The costs follow Interactive Brokers' style for US ETFs:

- Commission is the larger of USD 0.35 and USD 0.0035 per share, per fill.
- Slippage is 0.1% of the fill price, per fill.

The monthly resets cause small trades in every holding each month, and those are costed too.

## Switches

| Parameter | Values | Effect |
|---|---|---|
| assets | 5 (default) or 13 | Selects the version. For 13, also set StartDate to 2008-07-31. |
| costOn | 1 (default) or 0 | 1 = net of costs, 0 = before costs |

## Expected results (RealTest summary row, SIMULATED)

| Variant | Switches | NetProfit | Comp | ROR | MaxDD | MAR | Sharpe | Trades | PctWins |
|---|---|---|---|---|---|---|---|---|---|
| 5 assets, net | assets 5, costOn 1 | $1200292 | True | 4.14% | -15.75% | 0.26 | 0.54 | 952 | 67.44% |
| 5 assets, before costs | assets 5, costOn 0 | $1385696 | True | 4.56% | -15.62% | 0.29 | 0.59 | 951 | 72.24% |
| 13 assets, net | assets 13, costOn 1, StartDate 2008-07-31 | $1242957 | True | 4.50% | -13.42% | 0.34 | 0.58 | 2002 | 68.13% |

Figures are copied from RealTest's own summary row (USD 1,000,000 account, data to 2026-11-27).

## How to read the summary row

AccountSize is the sizing capital (USD 1,000,000), and every month's targets are a percentage of current equity, which means:

- ROR is the compound annual return.
- MaxDD is the largest peak-to-trough fall in daily equity. Faber's paper measures drawdowns on month-end values, so his figures look smaller.
- RealTest counts each fill-and-close of a position as a trade, so the monthly resets add many small "trades". Trades and PctWins are not the same thing as the paper's round trips.

## How it compares with the paper

Faber reports these figures for 1973-2012, before costs, with trades at the signal close: GTAA 5-asset 10.48% a year, 6.99% volatility, -9.54% maximum drawdown, against 9.92%, 10.28% and -46.00% for buy-and-hold (2013 update, Figure 18). This ETF test covers a later and shorter period in which T-bills paid far less. It also trades at the next open and pays costs. Returns are therefore lower than the paper's long-run figures. The pattern Faber describes still shows: volatility and drawdowns are much lower than buy-and-hold, and the portfolio is about two-thirds invested on average.

## Our view

This is a good, well documented strategy. It is simple and transparent, and it has held up out of sample in the way its author described. We use a sleeve of exposure to GTAA as a concept (tweaked to our own design) within The GANE Fund, because its very stable return profile closely suits that fund's investment goals. For The Aggressive Fund, though, it falls short of our higher return objectives, and we feel our Genesis algorithm achieves the intended risk/return objectives for that fund more comprehensively.

## To run

1. You need RealTest and a Norgate Data subscription covering US stocks and ETFs, with Norgate Data Updater running.
2. Open `RejectedIdea3.rts`, run Import (this creates RejectedIdea3.rtd), then run Test.
3. Do not run it with -orders. It is a research sample, not a live trading script.