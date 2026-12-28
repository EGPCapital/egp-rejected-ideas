# Rejected idea #12: Tactical Risk Rotation using the signaling power of Treasuries (TRRS)

A RealTest script that tests the Tactical Risk Rotation Strategy described by Michael Gayed and Charles Bilello: each month, hold the S&P 500 if 7-10 year Treasuries beat 20+ year Treasuries over the month just ended, and otherwise hold Treasuries.

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.

All results below are SIMULATED backtests, not live trading, and are not a recommendation to buy or sell anything. Past performance is not a reliable indicator of future performance. Results will differ with other data vendors, universes, date ranges or cost assumptions.

## Files

- `RejectedIdea12.rts` - the RealTest script.
- `README.md` - this file.

## The idea

Gayed and Bilello ("An Intermarket Approach to Tactical Risk Rotation: Using the Signaling Power of Treasuries to Generate Alpha and Enhance Asset Allocation", 2014) argue that the relative total return of intermediate and long-dated US Treasuries gives an early read on conditions that favour stocks or bonds. When the 10-year Treasury beats the 30-year over a month, investors are leaning towards growth and risk-taking. When the 30-year does better, investors are moving defensively, which the authors link to higher stock market volatility ahead.

The rule tested here, on the last trading day of each month, using month-end total-return closes:

1. If IEF (7-10 year Treasuries) returned more than TLT (20+ year Treasuries) over the month just ended, hold SPY for the next month.
2. Otherwise hold Treasuries for the next month: IEF in the paper's "TRRS 10" version, or TLT in its "TRRS 30" version.

The whole portfolio is held in one of the two. Orders are filled at the next day's open.

The source leaves some choices open, so the script makes these:

- IEF and TLT stand in for the 10-year and 30-year Treasuries, as the paper suggests for ETF implementations.
- SPY stands in for the stock market.
- The default defensive holding is IEF (TRRS 10).
- If the two Treasury returns are exactly equal, the portfolio holds Treasuries.
- Fills are at the next open after the month-end signal, rather than at the month-end close.

## Data

- Norgate Data US ETFs, daily bars, TotalReturn adjustment (dividends reinvested), plus the Fed Funds effective rate (%FFYE).
- USD account of USD 1,000,000, compounded. Idle cash earns Fed Funds minus 0.5%.
- The script imports from 26 July 2002, when IEF and TLT start. The test starts on 3 September 2002, the first trading day after the first month-end with a full prior month of IEF and TLT returns.

## Costs

Interactive Brokers fixed pricing for US stocks and ETFs:

- Commission is USD 0.005 per share, minimum USD 1, maximum 1% of trade value, per fill.
- Slippage is 0.05% of the fill price per fill.

## Switch

| Parameter | Values | Effect |
|---|---|---|
| bondPick | 1 (default) or 2 | 1 = hold IEF when defensive (TRRS 10), 2 = hold TLT when defensive (TRRS 30) |
| reverse | 0 (default) or 1 | 1 = reversed signal control: hold SPY when TLT beat IEF, otherwise hold Treasuries |
| costOn | 1 (default) or 0 | 1 = net of costs, 0 = before costs |
| commMult | 1 (default) or 2 | 2 = doubled commission |

## Expected results (SIMULATED)

All figures below are SIMULATED from RealTest over 3 September 2002 to 24 December 2026 (USD 1,000,000 starting equity, compounded; Sharpe and Sortino are net of the Fed Funds risk-free rate %FFYE). NetProfit, ROR, MaxDD, MAR, Sharpe, Volatility, Sortino and Trades are from RealTest's summary rows. The SPY row is from a buy-and-hold run of SPY over the same dates.

| Variant | NetProfit | ROR | MaxDD | MAR | Sharpe | Volatility | Sortino | Trades |
|---|---|---|---|---|---|---|---|---|
| TRRS 10, IEF when defensive (default) | $5,460,215 | 7.97% | -37.22% | 0.21 | 0.52 | 12.94% | 1.04 | 223 |
| TRRS 30, TLT when defensive (bondPick=2) | $6,237,071 | 8.44% | -39.95% | 0.21 | 0.48 | 15.79% | 0.98 | 229 |
| TRRS 10, reversed signal (reverse=1) | $1,982,443 | 4.72% | -35.55% | 0.13 | 0.25 | 15.11% | 0.58 | 221 |
| TRRS 30, reversed signal (bondPick=2, reverse=1) | $1,666,248 | 4.24% | -39.92% | 0.11 | 0.21 | 17.37% | 0.51 | 229 |
| TRRS 10, before costs (costOn=0) | $6,633,341 | 8.71% | -36.59% | 0.24 | 0.57 | 12.94% | 1.13 | 237 |
| TRRS 10, commission doubled (commMult=2) | $5,384,446 | 7.92% | -37.26% | 0.21 | 0.51 | 12.94% | 1.04 | 211 |
| SPY buy and hold (benchmark) | $11,584,515 | 11.11% | -54.79% | 0.20 | 0.56 | 18.60% | 1.03 | 1 |

By sub-period (SIMULATED daily equity, return a year / max drawdown):

- Sep 2002 - Dec 2009: TRRS 10 3.67% / -37.22%, against SPY 5.26% / -54.79%.
- 2010 - 2019: TRRS 10 7.89% / -15.60%, against SPY 13.36% / -19.29%.
- 2020 - Dec 2026: TRRS 10 12.81% / -25.61%, against SPY 14.25% / -33.63%.

## What the test shows

- TRRS reduced risk compared with holding SPY. TRRS 10's volatility was 12.94%, against 18.60% for SPY, and its max drawdown was -37.22%, against -54.79%. Its Sharpe ratio was 0.52, against 0.56 for SPY, and its Sortino ratio was 1.04, against 1.03.
- The return was lower than simply holding SPY: 7.97% a year against 11.11%. TRRS 30 returned 8.44% a year, with higher volatility (15.79%) and a deeper max drawdown (-39.95%) than TRRS 10.
- The signal worked in the direction the authors describe. Reversing it cut TRRS 10 to 4.72% a year and TRRS 30 to 4.24% a year. TRRS 10 held SPY in about 48% of months.
- From the close on 8 October 2007 to 9 March 2009, TRRS 10 lost 33.53%, while SPY lost 54.37%. TRRS 10's own deepest drawdown ran from 26 November 2007 to 9 March 2009. In the February-March 2020 sell-off (close on 18 February to 23 March 2020) TRRS 10 gained 6.32%, against a loss of 33.31% for SPY. In 2022 TRRS 10 lost 15.33%, against 18.14% for SPY.
- Costs matter with a fully invested monthly switch: TRRS 10 returned 8.71% a year before costs and 7.97% after. Doubling the commission changed the result only slightly, to 7.92%.

## Our view

Tactical Risk Rotation is a thoughtful intermarket idea: it takes its signal from the bond market rather than from stock prices, and in this test it did reduce volatility and drawdowns compared with holding SPY, including through the 2008 bear market and the 2020 sell-off. For our purposes, though, its simulated return was lower than holding SPY, and it does not add value within our strategy set for The Aggressive Fund. It is an interesting idea that may help many systematic traders, but we feel our Genesis approach achieves the intended risk/return objectives more comprehensively.

## To run

Requires RealTest and a Norgate Data US stocks/ETF subscription (with Norgate Data Updater running). Open `RejectedIdea12.rts`, run Import (creates `RejectedIdea12.rtd`), then run Test. Never run it with `-orders`.

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.
