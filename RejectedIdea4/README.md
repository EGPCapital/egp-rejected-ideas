# Rejected idea #4: Gary Antonacci's dual momentum (Global Equities Momentum)

A RealTest script that tests Gary Antonacci's Global Equities Momentum (GEM) dual momentum model, using US-listed ETFs.

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.

All results below are SIMULATED backtests, not live trading, and are not a recommendation to buy or sell anything. Past performance is not a reliable indicator of future performance. Results will differ with other data vendors, ETF choices, date ranges or cost assumptions.

## Files

- `RejectedIdea4.rts` - the RealTest script.
- `README.md` - this file.

## The idea

Antonacci combines two kinds of momentum (Dual Momentum Investing, 2014; "Risk Premia Harvesting Through Dual Momentum", SSRN 2042750). On the last trading day of each month:

1. Absolute momentum: if US stocks (the S&P 500) did not beat Treasury bills over the past 12 months, hold aggregate bonds.
2. Relative momentum: otherwise hold whichever of US stocks and non-US stocks had the higher 12-month return.

One fund is held at a time and the choice is reviewed monthly. The book reports that the model switched about 1.35 times a year.

In this script:

- Returns are total returns measured month-end to month-end over 12 months.
- Signals are taken on the last trading day of the month. Orders fill at the next day's open, because a fill at the signal close cannot be traded from end-of-day data.
- The whole account moves to the chosen fund each month.

## Assets

| Role | ETF | Note |
|---|---|---|
| US stocks | SPY | S&P 500 |
| Non-US stocks | VEU | The book uses MSCI ACWI ex-US. VEU tracks FTSE All-World ex-US. |
| Safe asset | AGG | US aggregate bonds, as in the book |
| Hurdle | BIL | 1-3 month Treasury bills. Used for the 12-month hurdle only, never held. |

## Data

- Norgate Data US ETFs, daily bars, total-return adjusted (dividends reinvested).
- USD account of USD 1,000,000, compounded.
- The first signal is 2008-05-30, when BIL (the youngest ETF, from 30 May 2007) has 12 months of history. The first trade is at the open on 2008-06-02.
- Data runs to 2026-11-30.

## Costs

The costs follow Interactive Brokers' style for US ETFs:

- Commission is the larger of USD 0.35 and USD 0.0035 per share, per fill.
- Slippage is 0.1% of the fill price, per fill.

## Switch

| Parameter | Values | Effect |
|---|---|---|
| costOn | 1 (default) or 0 | 1 = net of costs, 0 = before costs |

## Expected results (RealTest summary row, SIMULATED)

| Variant | Switch | NetProfit | Comp | ROR | MaxDD | MAR | Sharpe | Trades | PctWins |
|---|---|---|---|---|---|---|---|---|---|
| Net of costs | costOn 1 | $3135197 | True | 7.97% | -33.71% | 0.24 | 0.56 | 48 | 68.75% |
| Before costs | costOn 0 | $3398800 | True | 8.33% | -33.71% | 0.25 | 0.58 | 55 | 65.45% |

Figures are copied from RealTest's own summary row (USD 1,000,000 account, 2008-05-30 to 2026-11-30).

## How to read the summary row

AccountSize is the sizing capital (USD 1,000,000) and the account is reset to 100% in the chosen fund each month, so:

- ROR is the compound annual return and MaxDD is the largest peak-to-trough fall of daily equity.
- Sharpe is return divided by volatility with a zero risk-free rate, as RealTest reports it. The book's Sharpe ratio subtracts the Treasury-bill return, so it is not directly comparable.
- RealTest counts each fill-and-close of a position as a trade. Resizing to a percent of equity each month adds a few very small top-up trades, so Trades is not the number of switches. There were 29 switches between funds after the first purchase, about 1.6 a year.

## How it compares with the book

Antonacci reports these figures for GEM over 1974-2013, using index data (MSCI and Barclays indexes, Treasury bills), before costs and taxes: 17.43% a year, 12.64% standard deviation, Sharpe ratio 0.87 and maximum drawdown -22.7%, against 8.85% a year and -60.21% for the MSCI ACWI.

Those index histories are not available through Norgate Data, so this test cannot reproduce the 1974-2013 figures. It covers the ETF era instead, 2008 to 2026, and these results are lower than the book's. What we can compare:

- Mechanics: the model switched about 1.6 times a year here, against about 1.35 in the book.
- Independent ETF-era replications: a version of this test with fills at the signal close and no costs (calculated outside RealTest) returned 8.7% a year from 2008-05-30 (since November 2014: 7.4%), with a daily maximum drawdown of -33.7%. A public replication by Tactfolio (Aug 2008 to Dec 2026, SPY, VEU, BIL and aggregate bonds) shows 8.7% a year, -33.7% and a Sharpe ratio of 0.59 (since Nov 2014: 7.4%).
- Protection: GEM was +6.1% in 2008 against -33.8% for SPY. It did not avoid the March 2020 crash, which produced the -33.7% drawdown, because a 12-month signal reacts slowly to a fast fall.
- Return: over the same period, buy and hold of SPY with the same fills and costs (calculated outside RealTest) returned 11.4% a year with a maximum drawdown of -50.7%.

## Our view

This is an interesting idea that may help many systematic traders. It is simple, transparent and well documented, and it cut the 2008 drawdown as its author described. For our own portfolio, though, we feel our Genesis algorithm achieves the intended risk/return objectives more comprehensively, so we have not added it.

## To run

1. You need RealTest and a Norgate Data subscription covering US stocks and ETFs, with Norgate Data Updater running.
2. Open `RejectedIdea4.rts`, run Import (this creates RejectedIdea4.rtd), then run Test.
3. Do not run it with -orders. It is a research sample, not a live trading script.
