# Rejected idea #5: Nick Radge's 20% Flipper (Nasdaq-100 stocks)

A RealTest script that tests Nick Radge's "20% Flipper" trend-following rule on Nasdaq-100 stocks.

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.

All results below are SIMULATED backtests, not live trading, and are not a recommendation to buy or sell anything. Past performance is not a reliable indicator of future performance. Results will differ with other data vendors, universes, date ranges or cost assumptions.

## Files

- `RejectedIdea5.rts` - the RealTest script.
- `README.md` - this file.

## The idea

Radge describes the 20% Flipper in "Unholy Grails: A New Road to Wealth" (2012), chapter 16. He credits Martin Zweig's "Winning on Wall Street" (the 4% rule of Ned Davis). Every stock is either "up" or "down":

1. Buy when the price has risen 20% from its low since the stock last flipped down.
2. Sell when the price has fallen 20% from its high since the stock flipped up.

The book gives the rule but not every detail (look-back, bar size, position count, tie-break), so this script makes these choices:

- Weekly bars, closing prices only. Signals on the Friday close, orders at the next open.
- The zig-zag is calculated on a fully adjusted close (splits and dividends), so a split cannot look like a 20% move.
- A stock can only be bought while it is in the Nasdaq-100 on the signal date (Norgate historical constituents, so delisted and removed stocks are included).
- Up to 20 positions of 5% of equity each, no margin. If more stocks flip up than there are free slots, the more volatile ones (20-week volatility) go first.
- A position is held until its own sell signal even if the stock leaves the index. Delisted stocks exit at their last close.

These choices were picked because they came closest to Radge's own published Nasdaq-100 results. They are not the only reading of the rule.

## Data

- Norgate Data US stocks, daily data, Nasdaq-100 Current & Past with historical index membership, plus QQQ for the benchmark.
- Capital adjustment: fills are at as-traded prices and dividends are credited as cash.
- USD account of USD 1,000,000, compounded.
- The test runs from 2000-01-01 to 2026-12-04.

## Costs

Interactive Brokers fixed pricing for US stocks:

- Commission is USD 0.005 per share, minimum USD 1, maximum 1% of trade value, per fill.
- Slippage is 0.05% of the fill price per fill.

## Switch

| Parameter | Values | Effect |
|---|---|---|
| costOn | 1 (default) or 0 | 1 = net of costs, 0 = before costs |
| pct | 20 (default) | flip size in percent |
| pos | 20 (default) | maximum positions |

## Expected results (SIMULATED)

| Variant | Switch | NetProfit | Comp | ROR | MaxDD | MAR | Sharpe | Trades | PctWins |
|---|---|---|---|---|---|---|---|---|---|
| Net of costs | costOn 1 | USD 16709604 | True | 11.23% | -75.31% | 0.15 | 0.56 | 836 | 39.71% |
| Before costs | costOn 0 | USD 17661869 | True | 11.45% | -74.80% | 0.15 | 0.57 | 837 | 39.90% |

Figures are copied from RealTest's own summary row (USD 1,000,000 account, weekly bars, 3 Jan 2000 to 4 Dec 2026). Sharpe and volatility in RealTest are based on weekly returns here, so they differ a little from daily-based figures. The QQQ_BuyHold benchmark in the script is a chart reference only: on weekly bars it starts slightly above 100% invested, so its curve is not quoted.


## How it compares with the author

- Radge's own Nasdaq-100 figure: "CAGR since release +21.9%" on the Nasdaq-100, 14 years out of sample (his X post, 14 November 2026). The RealTest script from November 2012 to December 2026 returned 20.9% a year net of costs, within about 1 point.
- Radge's own chart on the Nasdaq-100 starts in 2003 and grows $1 to roughly $55, about 18% a year. The RealTest script from January 2003 returned 17.5% a year to December 2026 (17.7% a year to 13 November 2026, the date of Radge's post).
- The book's All Ordinaries test (1997 to June 2011) reports 30.81% a year with a maximum drawdown of -35.3% and a win rate of about 40%. We cannot reproduce the Australian figures: with historical All Ordinaries members, weekly closes, 20 positions, a A$1 million daily turnover filter and Australian brokerage, 2000 to June 2011 returned 6.9% a year with a maximum drawdown of -68%. Our window starts in 2000, the book's liquidity, position and tie-break rules are not public, and the 2008 fall was large. Treat the Australian result as not replicated.
- Mechanics match the book on the Nasdaq-100 test: about 40% of trades win and the average win is about 3.3 times the average loss (book: about 40% and about 3 to 1).

## What the test shows

- 2000 to 2026: the Flipper returned 11.23% a year with a maximum drawdown of -75.3% (RealTest). Buying and holding QQQ (Norgate total return, weekly closes from 7 Jan 2000) returned 8.4% a year with a maximum drawdown of -83%.
- Since 2012 the Flipper returned 20.6% a year with a maximum drawdown of -41% (RealTest). QQQ returned 18.8% a year with -35%.
- The Flipper is long stocks and moves with the Nasdaq-100: its daily correlation with QQQ is 0.82, and its volatility (24% a year on weekly returns in RealTest) is about the same as QQQ's. The drawdown was still severe because the rule averaged about 92% invested: repeated 20% bear-market rallies kept triggering new buys.
- Using a survivor-only list of today's Nasdaq-100 stocks would show 22% a year from 2000, nearly double the honest figure. Historical constituents matter here.

## Our view

This is an interesting idea that may help many systematic traders. It is simple, transparent and well documented, and Radge has published it openly for years. For our own portfolio, though, we feel our Genesis algorithm achieves the intended risk/return objectives more comprehensively, so we have not added it.

## To run

1. You need RealTest and a Norgate Data subscription covering US stocks with historical index constituents, with Norgate Data Updater running.
2. Open `RejectedIdea5.rts`, run Import (this creates RejectedIdea5.rtd), then run Test.
3. Do not run it with -orders. It is a research sample, not a live trading script.
