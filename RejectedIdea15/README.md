# Rejected idea #15: All Weather (All Seasons) portfolio

A RealTest script that tests the simplified All Weather allocation that Ray Dalio described to Tony Robbins: a fixed mix of 30% US stocks, 40% long-term Treasuries, 15% intermediate Treasuries, 7.5% gold and 7.5% commodities, rebalanced regularly.

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.

All results below are SIMULATED backtests, not live trading, and are not a recommendation to buy or sell anything. Past performance is not a reliable indicator of future performance. Results will differ with other data vendors, universes, date ranges or cost assumptions.

## Files

- `RejectedIdea15.rts` - the RealTest script.
- `README.md` - this file.

## The idea

Bridgewater Associates, the firm Ray Dalio founded, launched its All Weather strategy in 1996. It aims to balance risk across the four broad economic settings of rising or falling growth and rising or falling inflation, so that the portfolio is not dependent on any one of them. Bridgewater's own version uses leverage and does not publish fixed weights.

The fixed mix tested here is the simplified version Dalio gave Tony Robbins for individual investors, set out in Robbins's book "MONEY Master the Game" (2014), where it is called the All Seasons portfolio:

- 30% US stocks (SPY)
- 40% long-term US Treasuries (TLT)
- 15% intermediate US Treasuries (IEF)
- 7.5% gold (GLD)
- 7.5% commodities (DBC)

Bonds are 55% of the mix because they swing less than stocks. Gold and commodities are there for inflation.

The mix is bought on the first day of the test and reset to these weights on the last trading day of each year. Orders are filled at the next day's open.

The source leaves some choices open, so the script makes these:

- Robbins says the mix "must be regularly rebalanced", at least once a year. The default rebalances once a year, at the year-end close. mode=2 rebalances monthly instead.
- The five parts are represented by SPY, TLT, IEF, GLD and DBC, the usual ETF stand-ins.
- Fills are at the next open after the rebalance signal. The starting mix is bought at the open on the second day of the test.

## Data

- Norgate Data US ETFs, daily bars, TotalReturn adjustment (dividends reinvested), and the Fed Funds effective rate (%FFYE).
- USD account of USD 1,000,000, compounded. Idle cash earns Fed Funds minus 0.5%.
- The test starts on 6 February 2006, the first trading day of DBC, the last of the five funds to list.

## Costs

Interactive Brokers fixed pricing for US stocks and ETFs:

- Commission is USD 0.005 per share, minimum USD 1, maximum 1% of trade value, per fill.
- Slippage is 0.05% of the fill price per fill.

## Switch

| Parameter | Values | Effect |
|---|---|---|
| mode | 1 (default), 2 or 3 | 1 = All Weather, yearly rebalance, 2 = All Weather, monthly rebalance, 3 = 60/40 control (60% SPY, 40% AGG, yearly rebalance) |
| costOn | 1 (default) or 0 | 1 = net of costs, 0 = before costs |
| commMult | 1 (default) or 2 | 2 = doubled commission |

## Expected results (SIMULATED)

All figures below are SIMULATED from RealTest over 6 February 2006 to 30 December 2026 (USD 1,000,000 starting equity, compounded; Sharpe is net of the Fed Funds risk-free rate %FFYE). NetProfit, ROR, MaxDD, MAR, Sharpe and Trades are from RealTest's summary rows. Volatility is the annualised standard deviation of daily returns from RealTest's equity curve. The SPY row is the buy-and-hold benchmark in the same run.

| Variant | NetProfit | ROR | MaxDD | MAR | Sharpe | Volatility | Trades |
|---|---|---|---|---|---|---|---|
| All Weather, yearly rebalance (default) | $2,663,511 | 6.46% | -22.95% | 0.28 | 0.59 | 8.03% | 105 |
| All Weather, monthly rebalance (mode=2) | $2,518,581 | 6.25% | -23.66% | 0.26 | 0.56 | 8.14% | 1230 |
| 60/40 control, yearly (mode=3) | $3,993,936 | 8.03% | -33.79% | 0.24 | 0.58 | 11.31% | 42 |
| All Weather before costs (costOn=0) | $2,671,944 | 6.47% | -22.94% | 0.28 | 0.59 | 8.02% | 105 |
| SPY buy and hold (benchmark) | $7,442,298 | 10.79% | -55.11% | 0.20 | 0.53 | 19.23% | 1 |

By sub-period (SIMULATED daily equity, return a year / max drawdown):

- Feb 2006 - Dec 2009: All Weather 5.77% / -14.27%, against SPY -1.08% / -55.11%.
- 2010 - 2019: All Weather 7.96% / -8.11%, against SPY 13.42% / -19.34%.
- 2020 - Dec 2026: All Weather 4.58% / -22.95%, against SPY 13.99% / -33.70%.

## What the test shows

- All Weather earned 6.46% a year, against 10.79% for SPY and 8.03% for the 60/40 control, with much lower volatility (8.03%, against 19.23% for SPY and 11.31% for 60/40).
- Its maximum drawdown was -22.95%, against -55.11% for SPY and -33.79% for 60/40. Its Sharpe ratio was 0.59, against 0.53 for SPY and 0.58 for 60/40.
- From the close on 9 October 2007 to 9 March 2009, All Weather lost 6.94%, while SPY lost 55.11%. In the February-March 2020 sell-off (close on 19 February to 23 March 2020) it lost 5.34%, against 33.70% for SPY.
- In 2022, when stocks and bonds fell together, All Weather lost 18.74%, against 18.17% for SPY and 16.08% for 60/40. Its worst drawdown, -22.95%, came in 2022.
- Rebalancing monthly instead of yearly made little difference: 6.25% a year with a maximum drawdown of -23.66%.
- Costs were small: 6.47% a year before costs and 6.46% after.

## Our view

The All Weather portfolio is a sensible, low-maintenance way to spread risk across economic conditions, and in this test it delivered much smaller drawdowns and lower volatility than holding stocks. For our purposes, though, its simulated return was well below holding SPY and below a simple 60/40 mix, and well short of the return profile The Aggressive Fund seeks, and it does not add value within our strategy set. It is an interesting idea that may help many systematic traders, but we feel our Genesis approach achieves the intended risk/return objectives more comprehensively.

## To run

Requires RealTest and a Norgate Data US stocks/ETF subscription (with Norgate Data Updater running). Open `RejectedIdea15.rts`, run Import (creates `RejectedIdea15.rtd`), then run Test. Never run it with `-orders`.

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.
