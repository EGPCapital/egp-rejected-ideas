# Rejected idea #9: Protective Asset Allocation (PAA)

A RealTest script that tests Protective Asset Allocation, the monthly dual-momentum strategy of Wouter J. Keller and Jan Willem Keuning: hold the strongest of 12 global asset-class ETFs, and move an increasing share into intermediate US Treasuries as more of those assets fall into a downtrend.

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.

All results below are SIMULATED backtests, not live trading, and are not a recommendation to buy or sell anything. Past performance is not a reliable indicator of future performance. Results will differ with other data vendors, universes, date ranges or cost assumptions.

## Files

- `RejectedIdea9.rts` - the RealTest script.
- `README.md` - this file.

## The idea

Keller and Keuning ("Protective Asset Allocation (PAA): A Simple Momentum-Based Alternative for Term Deposits", SSRN 2759734, April 2016) designed a long-only tactical allocation meant to behave like a term deposit: rarely lose money over any 12-month stretch, without giving up much return. Their addition to dual momentum is breadth-based crash protection: the more assets in the universe are in a downtrend, the more of the portfolio moves to bonds, and the shift is faster than in plain trend-following.

The rule tested here, on the last trading day of each month:

1. For each of 12 risky assets, compute momentum MOM = month-end close / average of the last 13 month-end closes - 1.
2. Count n, the number of risky assets with MOM > 0.
3. Set the bond fraction BF = (12 - n) / (12 - prot x 12 / 4), kept between 0% and 100%. With the paper's high protection (prot = 2, "PAA2"), BF = (12 - n) / 6, so the portfolio is 100% in bonds whenever 6 or fewer assets have positive momentum.
4. Split the remaining 1 - BF equally over the 6 risky assets with the highest MOM.
5. Put BF in the crash-protection asset: IEF by default, or whichever of SHY and IEF has the higher MOM (cpMode = 2).

The risky universe is SPY, QQQ, IWM (US equities), VGK, EWJ (developed international), EEM (emerging markets), IYR (US REITs), GSG (commodities), GLD (gold), HYG (high-yield bonds), LQD (investment-grade corporate bonds) and TLT (long-term US Treasuries).

The sources leave some choices open, so the script makes these:

- Crash-protection asset: IEF (cpMode = 1, default). The paper also tests rotating the safety asset between SHY and IEF, available as cpMode = 2.
- Fills at the next day's open after the month-end signal, rather than at the month-end close.
- Positions are resized to their target weights each month, trading only the differences.

## Data

- Norgate Data US ETFs, daily bars, TotalReturn adjustment (dividends reinvested), plus the Fed Funds effective rate (%FFYE).
- USD account of USD 1,000,000, compounded. Idle cash earns Fed Funds minus 0.5%.
- The script imports from 2006-01-01 so the 13 month-end closes are available before the test starts on 1 May 2008. That is the first trading day after HYG (listed April 2007) has 13 month-end closes, so every asset's momentum uses actual ETF prices rather than proxies.

## Costs

Interactive Brokers fixed pricing for US stocks and ETFs:

- Commission is USD 0.005 per share, minimum USD 1, maximum 1% of trade value, per fill.
- Slippage is 0.05% of the fill price per fill.

## Switch

| Parameter | Values | Effect |
|---|---|---|
| cpMode | 1 (default) or 2 | crash-protection asset: 1 = IEF, 2 = best of SHY and IEF by momentum |
| prot | 2 (default), 1 or 0 | protection factor: 2 = PAA2 high protection, 1 = medium, 0 = low |
| costOn | 1 (default) or 0 | 1 = net of costs, 0 = before costs |
| commMult | 1 (default) or 2 | 2 = doubled commission |

## Expected results (SIMULATED)

All figures below are SIMULATED from RealTest's summary rows over 1 May 2008 to 18 December 2026 (USD 1,000,000 starting equity, compounded; Sharpe and Sortino are net of the Fed Funds risk-free rate %FFYE).

| Variant | NetProfit | ROR | MaxDD | MAR | Sharpe | Volatility | Sortino | Trades |
|---|---|---|---|---|---|---|---|---|
| PAA2, crash protection in IEF (default) | $2,411,951 | 6.84% | -20.00% | 0.34 | 0.60 | 9.28% | 1.21 | 1,159 |
| PAA2, crash protection rotated SHY/IEF (cpMode=2) | $2,060,872 | 6.22% | -14.36% | 0.43 | 0.57 | 8.59% | 1.15 | 1,168 |
| PAA2, IEF, before costs (costOn=0) | $2,605,731 | 7.15% | -19.87% | 0.36 | 0.63 | 9.28% | 1.26 | 1,162 |
| PAA2, IEF, commission doubled (commMult=2) | $2,390,028 | 6.80% | -20.01% | 0.34 | 0.59 | 9.28% | 1.20 | 1,158 |
| PAA1, medium protection, IEF (prot=1) | $3,017,251 | 7.77% | -20.21% | 0.38 | 0.67 | 9.70% | 1.30 | 1,342 |
| PAA0, low protection, IEF (prot=0) | $3,369,948 | 8.25% | -19.53% | 0.42 | 0.70 | 9.97% | 1.33 | 1,519 |
| 60/40 SPY/IEF, monthly rebalanced | $3,321,321 | 8.12% | -31.68% | 0.26 | 0.63 | 11.11% | 1.21 | 432 |
| SPY buy and hold (benchmark) | $6,385,580 | 11.22% | -51.55% | 0.22 | 0.57 | 19.75% | 1.00 | 1 |

By sub-period (SIMULATED daily equity, return a year / max drawdown):

- May 2008 - Dec 2009: default PAA2 7.64% / -10.40%, against SPY -11.02% / -51.55% and 60/40 -4.34% / -31.68%.
- 2010 - 2019: default PAA2 6.61% / -14.36%, against SPY 13.45% / -19.36% and 60/40 10.09% / -10.60%.
- 2020 - Dec 2026: default PAA2 6.98% / -20.00%, against SPY 14.01% / -33.74% and 60/40 8.48% / -21.26%.

## What the test shows

- Crash protection worked in equity bear markets. From 1 May 2008 to the SPY low on 9 March 2009, default PAA2 gained 9.56% with a max drawdown of -6.03%, while SPY lost 50.89% and 60/40 lost 31.18%. In the February-March 2020 sell-off (19 Feb to 23 Mar 2020) PAA2 lost 1.05%, against -33.74% for SPY and -18.90% for 60/40.
- Over the full window the default rule's volatility was 9.28%, against 19.75% for SPY and 11.11% for 60/40, and its max drawdown was -20.00%, against -51.55% and -31.68%.
- The cost of that protection is return. Default PAA2 returned 6.84% a year, against 8.12% for 60/40 and 11.22% for SPY, with a similar Sharpe ratio (0.60, against 0.63 and 0.57). On average about half the portfolio sat in IEF.
- The weakest stretch was 2022, when stocks and bonds fell together. Default PAA2 lost 15.95% in 2022, and its max drawdown of -20.00% ran from November 2021 to October 2022. Rotating the crash-protection asset between SHY and IEF (cpMode=2) lost 6.15% in 2022 and cut the full-window max drawdown to -14.36%, at a lower return of 6.22% a year.
- Costs are small with monthly resizing (about 0.3 percentage points a year: 7.15% before costs against 6.84% after).

## Our view

Protective Asset Allocation is a thoughtful, well-documented approach to crash protection, and its breadth rule did what the authors describe in 2008 and 2020. For our purposes, though, it is a defensive allocation that spends much of its time in bonds, and its simulated return and risk-adjusted results do not add value within our strategy set for The Aggressive Fund. It is an interesting idea that may help many systematic traders, but we feel our Genesis algorithm achieves the intended risk/return objectives more comprehensively.

## To run

Requires RealTest and a Norgate Data US stocks/ETF subscription (with Norgate Data Updater running). Open `RejectedIdea9.rts`, run Import (creates `RejectedIdea9.rtd`), then run Test. Never run it with `-orders`.

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.
