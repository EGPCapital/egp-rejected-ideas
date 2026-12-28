# Rejected idea #14: Countercyclical Asset Allocation

A RealTest script that tests the countercyclical asset allocation described by Graham Infinger of Verdad: hold stocks and small-cap value when credit spreads are wide, and when spreads are tight hold stocks, small-cap value and gold if the yield curve is flat, or bonds and a small allocation to small-cap value if it is steep, with a 200-day trend rule that moves the stock and gold holdings to Treasuries in a downtrend.

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.

All results below are SIMULATED backtests, not live trading, and are not a recommendation to buy or sell anything. Past performance is not a reliable indicator of future performance. Results will differ with other data vendors, universes, date ranges or cost assumptions.

## Files

- `RejectedIdea14.rts` - the RealTest script.
- `README.md` - this file.

## The idea

Infinger (Verdad, "Designing a Countercyclical Strategy", 12 April 2021, and "Testing a Countercyclical Approach to Asset Allocation", 19 April 2021) uses two business-cycle indicators, the credit spread and the slope of the yield curve, to decide which assets to hold, and adds a trend rule to reduce drawdowns.

On the last trading day of each month, using the latest monthly readings available:

1. Credit spread = Moody's Baa corporate bond yield minus the 10-year Treasury yield. Curve slope = the 10-year Treasury yield minus the 1-year Treasury yield. Each is compared with its median over the last 120 monthly readings.
2. Spread above its median: Growth, 50% SPY, 40% IWN (US small-cap value), 10% GLD.
3. Spread at or below its median and slope below its median: Inflation, 50% SPY, 10% IWN, 40% GLD.
4. Spread at or below its median and slope at or above its median: Slowdown, 50% LQD (investment-grade corporate bonds), 40% IEF (7-10 year Treasuries), 10% IWN.

Every day, SPY moves to IEF after 5 closes in a row below its 200-day average, and returns after 5 closes in a row above it. GLD follows the same rule on its own 200-day average.

Orders are filled at the next day's open. The portfolio is reset to its target weights at each month-end and whenever a target changes.

The source leaves some choices open, so the script makes these:

- Verdad describes a high-yield credit spread. This script uses the Moody's Baa spread, which has a long daily history in Norgate's economic data (%COBAA, with %10YTCM and %1YTCM for the Treasury yields).
- The spread and slope are sampled at month-ends. The script uses the previous month-end sample, so a reading is only used after its month has ended.
- The trend rule sends SPY and GLD to IEF.
- Fills are at the next open after the signal.

## Data

- Norgate Data US ETFs, daily bars, TotalReturn adjustment (dividends reinvested), the Moody's Baa yield and the 10-year and 1-year Treasury yields from Norgate's economic data, and the Fed Funds effective rate (%FFYE).
- USD account of USD 1,000,000, compounded. Idle cash earns Fed Funds minus 0.5%.
- The script imports from 3 January 1994 so that the 120-month medians are available. The test starts on 1 December 2004, the first trading day after IWN, GLD and the other funds all have history and the medians are formed.

## Costs

Interactive Brokers fixed pricing for US stocks and ETFs:

- Commission is USD 0.005 per share, minimum USD 1, maximum 1% of trade value, per fill.
- Slippage is 0.05% of the fill price per fill.

## Switch

| Parameter | Values | Effect |
|---|---|---|
| trendOn | 1 (default) or 0 | 1 = with the 200-day trend rule, 0 = business-cycle allocation only |
| costOn | 1 (default) or 0 | 1 = net of costs, 0 = before costs |
| commMult | 1 (default) or 2 | 2 = doubled commission |

## Expected results (SIMULATED)

All figures below are SIMULATED from RealTest over 1 December 2004 to 24 December 2026 (USD 1,000,000 starting equity, compounded; Sharpe and Sortino are net of the Fed Funds risk-free rate %FFYE). NetProfit, ROR, MaxDD, MAR, Sharpe, Volatility, Sortino and Trades are from RealTest's summary rows. The SPY row is from a buy-and-hold run of SPY over the same dates.

| Variant | NetProfit | ROR | MaxDD | MAR | Sharpe | Volatility | Sortino | Trades |
|---|---|---|---|---|---|---|---|---|
| Countercyclical allocation with the trend rule (default) | $8,683,852 | 10.84% | -23.51% | 0.46 | 0.79 | 11.53% | 1.49 | 818 |
| Business-cycle allocation only, no trend rule (trendOn=0) | $11,415,232 | 12.10% | -48.69% | 0.25 | 0.67 | 16.05% | 1.23 | 781 |
| With the trend rule, before costs (costOn=0) | $9,150,719 | 11.08% | -23.47% | 0.47 | 0.81 | 11.53% | 1.52 | 825 |
| SPY buy and hold (benchmark) | $8,398,095 | 10.64% | -55.30% | 0.19 | 0.53 | 18.92% | 0.99 | 1 |

By sub-period (SIMULATED daily equity, return a year / max drawdown):

- Dec 2004 - Dec 2009: strategy 10.03% / -23.51%, against SPY 0.74% / -55.30%.
- 2010 - 2019: strategy 10.64% / -16.77%, against SPY 13.28% / -19.37%.
- 2020 - Dec 2026: strategy 11.30% / -21.45%, against SPY 14.14% / -33.75%.

## What the test shows

- With the trend rule, the strategy returned 10.84% a year, close to SPY's 10.64%, with lower volatility (11.53% against 18.92%) and a smaller maximum drawdown (-23.51% against -55.30%). Its Sharpe ratio was 0.79, against 0.53 for SPY, and its Sortino ratio was 1.49, against 0.99.
- Without the trend rule, the business-cycle allocation returned more, 12.10% a year, but its maximum drawdown was -48.69% and its volatility was 16.05%. The trend rule gave up some return in exchange for a much smaller drawdown.
- From the close on 8 October 2007 to 9 March 2009, the strategy lost 14.76%, while SPY lost 54.88%. In the February-March 2020 sell-off (close on 18 February to 23 March 2020) it lost 17.85%, against 33.43% for SPY. In 2022 it lost 14.35%, against 18.19% for SPY.
- From the end of April 2021 to 24 December 2026 the strategy returned 9.74% a year, against 12.19% for SPY, with a smaller maximum drawdown (-19.05% against -24.51%).
- Costs mattered modestly: 11.08% a year before costs and 10.84% after.

## Our view

The countercyclical allocation is a thoughtful business-cycle idea. In this ETF-era test it earned about the same as holding SPY, with smaller drawdowns, and the trend rule did most of the work of reducing those drawdowns. For our purposes, though, a return close to SPY's is well short of the return profile The Aggressive Fund seeks, and it does not add value within our strategy set. It is an interesting idea that may help many systematic traders, but we feel our Genesis approach achieves the intended risk/return objectives more comprehensively.

## To run

Requires RealTest and a Norgate Data US stocks/ETF subscription that includes Norgate's economic data (with Norgate Data Updater running). Open `RejectedIdea14.rts`, run Import (creates `RejectedIdea14.rtd`), then run Test. Never run it with `-orders`.

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.
