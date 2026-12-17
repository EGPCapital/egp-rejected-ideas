# Rejected idea #7: Low-volatility stocks (Russell 1000)

A RealTest script that tests the low-volatility anomaly described by Pim van Vliet and David Blitz: hold the least volatile large US stocks.

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.

All results below are SIMULATED backtests, not live trading, and are not a recommendation to buy or sell anything. Past performance is not a reliable indicator of future performance. Results will differ with other data vendors, universes, date ranges or cost assumptions.

## Files

- `RejectedIdea7.rts` - the RealTest script.
- `README.md` - this file.

## The idea

Blitz and van Vliet ("The Volatility Effect: Lower Risk Without Lower Return", Journal of Portfolio Management, 2007, [SSRN 980865](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=980865)) and van Vliet and de Koning (*High Returns from Low Risk: A Remarkable Stock Market Paradox*, Wiley) show that low-volatility stocks have historically earned about the same as the market, or more, with much less risk. The authors publish their volatility-sorted decile portfolios free at paradoxinvesting.com/data (36-month volatility, largest 1,000 US stocks, equal weight, rebalanced quarterly, from 1929).

The rule tested here, on the last trading day of March, June, September and December:

1. Volatility is the standard deviation of a stock's past 36 months of returns.
2. Rank Russell 1000 members by volatility and hold the 100 least volatile at equal weight.
3. Sell a holding at the next quarter-end if it is no longer among the 100, or has left the index.

The sources leave some choices open, so the script makes these:

- Universe: Russell 1000 members on the signal date (Norgate historical constituents, so no survivorship bias), price above USD 1. The authors use the largest 1,000 NYSE, AMEX and NASDAQ stocks, so the universes are close and both lowest deciles hold about 100 names.
- Volatility uses overlapping 21-trading-day (about one month) returns over 756 trading days, rather than 36 calendar-month returns.
- Signals on the quarter-end close; orders at the next open.
- Holdings that stay selected are not re-weighted back to equal weight each quarter (the authors' portfolios are).
- No sector cap, no market filter, and no momentum or payout screen. Those belong to the authors' separate "Conservative Formula", which needs point-in-time payout data that Norgate does not provide.

## Data

- Norgate Data US stocks, daily data, Russell 1000 Current & Past with historical index membership, plus SPY for the benchmark.
- Capital adjustment: fills are at as-traded prices and dividends are credited as cash.
- USD account of USD 1,000,000, compounded, no margin.
- The script imports from 1996 so that the 36-month look-back is full when the test starts on 3 January 2000.

## Costs

Interactive Brokers fixed pricing for US stocks:

- Commission is USD 0.005 per share, minimum USD 1, maximum 1% of trade value, per fill.
- Slippage is 0.05% of the fill price per fill.

## Switch

| Parameter | Values | Effect |
|---|---|---|
| pick | 1 (default) or 2 | 1 = 100 lowest-volatility stocks (the rule), 2 = 100 highest-volatility stocks (a control) |
| pos | 100 (default) | names held |
| volBars | 756 (default) | volatility look-back in trading days (252 = 12 months) |
| costOn | 1 (default) or 0 | 1 = net of costs, 0 = before costs |
| commMult | 1 (default) or 2 | 2 = doubled commission |
| minDV | 0 (default) | optional minimum 20-day average dollar volume, USD |

## Expected results (SIMULATED)

| Variant | Switch | NetProfit | ROR | MaxDD | MAR | Sharpe | Volatility | Sortino | Trades |
|---|---|---|---|---|---|---|---|---|---|
| 100 lowest-volatility (the rule) | pick 1 | USD 11954434 | 10.07% | -39.83% | 0.25 | 0.61 | 13.82% | 1.19 | 1324 |
| 100 highest-volatility (control) | pick 2 | USD 3551807 | 5.86% | -80.60% | 0.07 | 0.27 | 33.13% | 0.54 | 1397 |
| SPY buy and hold | benchmark | USD 4656515 | 6.73% | -49.96% | 0.13 | 0.46 | 17.00% | 0.73 | 1 |

Figures are copied from RealTest's own summary rows (3 January 2000 to 4 December 2026, daily bars, USD 1,000,000, net of costs). Sharpe and Sortino are RealTest's, net of the risk-free rate.

## What the test shows

- Against SPY buy and hold, the low-volatility rule returned a simulated 10.07% a year against 6.73%, about 50% more, with a maximum drawdown of -39.83% against -49.96%, about 20% lower. Its volatility was also lower (13.82% against 17.00%).
- Against the 100 highest-volatility stocks (the control), the low-volatility rule returned a simulated 10.07% a year against 5.86%, with a maximum drawdown of -39.83% against -80.60%, roughly half. In this period the low-volatility stocks did not give up return to the most volatile stocks; they earned more, with far less risk.
- The low-volatility rule had the highest Sharpe (0.61) and Sortino (1.19) of the three.

## Our view

As a stand-alone strategy, low-volatility stocks compare very well with buy and hold: about 50% more annual return with about 20% lower drawdown (simulated). It would make an excellent sleeve in an automated portfolio. We have not added it to The Aggressive Fund only because of the ambitious risk/return profile our Genesis algorithm targets. This script is here so you can run the test and make your own assessment.

## To run

1. You need RealTest and a Norgate Data subscription covering US stocks with historical index constituents, with Norgate Data Updater running.
2. Open `RejectedIdea7.rts`, run Import (this creates RejectedIdea7.rtd), then run Test. Set pick to 2 to run the highest-volatility control.
3. Do not run it with -orders. It is a research sample, not a live trading script.

Simulated, back-tested results. Past performance is not a reliable indicator of future performance.
