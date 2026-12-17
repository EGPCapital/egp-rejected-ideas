# Rejected idea #8: Volatility targeting on US equities (SPY)

A RealTest script that tests daily volatility targeting on US equities, as described by Campbell Harvey, Sandy Rattray, Otto Van Hemert and colleagues: scale equity exposure inversely to recent realized volatility to hold portfolio risk near a steady target.

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.

All results below are SIMULATED backtests, not live trading, and are not a recommendation to buy or sell anything. Past performance is not a reliable indicator of future performance. Results will differ with other data vendors, universes, date ranges or cost assumptions.

## Files

- `RejectedIdea8.rts` - the RealTest script.
- `README.md` - this file.

## The idea

Harvey, Hoyle, Korgaonkar, Rattray, Sargaison and Van Hemert ("The Impact of Volatility Targeting", Journal of Portfolio Management 45(1), Fall 2018, pp. 14-33, SSRN 3175538; also in Harvey, Rattray and Van Hemert, *Strategic Risk Management*, Wiley 2021) show that scaling a risk asset inversely to its recent realized volatility sharply reduces the volatility of volatility and left-tail risk, and historically lifted the Sharpe ratio of US equities.

The rule tested here, on each trading day:

1. Estimate annualized volatility of SPY using a zero-mean exponentially weighted moving average (EWMA) of squared daily returns with a 20-day half-life.
2. Lag the volatility estimate by one extra trading day (using returns up to t-2 before filling at day t open), matching the paper's 24-hour implementation lag.
3. Set target SPY weight to `targetVol / estimatedVol`, capped at `maxLev` (100% by default for an unlevered cash-only ETF account; set `maxLev` to 200 to allow up to 2x leverage).

The sources leave some choices open, so the script makes these:

- Instrument: SPY (Norgate TotalReturn adjustment, dividends reinvested) rather than S&P 500 futures or Fama-French excess returns.
- Cash and margin rates: idle cash earns Fed Funds minus 0.5% (`CashIntPct: -0.5`); margin borrowing above 100% pays Fed Funds plus 1.5% (`MarginIntPct: 1.5`), both referenced to `%FFYE`.
- No ex-post full-sample rescaling constant `k` (the paper uses a full-sample constant to set realized volatility to exactly 10%).
- Optional rebalance deadband (`rebalBand: 0` by default for daily resizing as in the paper).

## Data

- Norgate Data US ETFs (`SPY`) and Fed Funds effective rate (`%FFYE`), daily bars, TotalReturn adjustment.
- USD account of USD 1,000,000, compounded, margin account type (no margin is used at the default `maxLev: 100`).
- The script imports from 1998-01-01 so the 20-day half-life EWMA is fully warmed up before the test starts on 3 January 2000.

## Costs

Interactive Brokers fixed pricing for US stocks and ETFs:

- Commission is USD 0.005 per share, minimum USD 1, maximum 1% of trade value, per fill.
- Slippage is 0.05% of the fill price per fill.

## Switch

| Parameter | Values | Effect |
|---|---|---|
| targetVol | 10 (default) | target annualized volatility in percent |
| maxLev | 100 (default) or 200 | maximum SPY weight in percent (100 = unlevered, 200 = up to 2x levered) |
| halfLife | 20 (default) | EWMA half-life in trading days (e.g. 60 for slower scaling) |
| volLag | 1 (default) or 0 | 1 = 24-hour lag (returns up to t-2), 0 = previous close |
| rebalBand | 0 (default) | minimum weight change in percentage points before trading (e.g. 5) |
| costOn | 1 (default) or 0 | 1 = net of costs, 0 = before costs |
| commMult | 1 (default) or 2 | 2 = doubled commission |

## Expected results (SIMULATED)

All figures below are SIMULATED from RealTest's summary rows over 3 January 2000 to 16 December 2026 (USD 1,000,000 starting equity, compounded; Sharpe and Sortino are net of the Fed Funds risk-free rate `%FFYE`).

| Variant | NetProfit | ROR | MaxDD | MAR | Sharpe | Volatility | Sortino | Trades | AvgExp |
|---|---|---|---|---|---|---|---|---|---|
| 10% vol target, unlevered (`maxLev=100`, default) | $3,436,615 | 5.74% | -26.51% | 0.22 | 0.39 | 10.22% | 0.93 | 5,806 | 69.06% |
| 10% vol target, up to 2x (`maxLev=200`) | $3,508,970 | 5.80% | -26.51% | 0.22 | 0.39 | 10.50% | 0.91 | 6,692 | 71.96% |
| Unlevered, before costs (`costOn=0`) | $3,627,610 | 5.90% | -26.22% | 0.23 | 0.41 | 10.22% | 0.95 | 5,811 | 69.06% |
| Unlevered, commission doubled (`commMult=2`) | $3,407,635 | 5.71% | -26.60% | 0.21 | 0.39 | 10.22% | 0.93 | 5,812 | 69.06% |
| Unlevered, 5-pt deadband (`rebalBand=5`) | $3,498,609 | 5.77% | -25.34% | 0.23 | 0.40 | 10.09% | 0.95 | 526 | 68.09% |
| Unlevered, 60-day half-life (`halfLife=60`) | $3,256,347 | 5.57% | -23.42% | 0.24 | 0.38 | 10.16% | 0.91 | 6,062 | 64.86% |
| 15% vol target, unlevered (`targetVol=15`) | $5,220,210 | 7.10% | -39.50% | 0.18 | 0.42 | 13.51% | 0.90 | 3,004 | 86.50% |
| SPY buy and hold (benchmark) | $6,558,404 | 7.87% | -55.88% | 0.14 | 0.38 | 19.51% | 0.76 | 1 | 100.99% |

By sub-period (SIMULATED daily equity, return a year / max drawdown):

- 2000-2009: default rule 1.92% / -26.51% against SPY -0.92% / -55.62%.
- 2010-2019: default rule 8.55% / -12.98% against SPY 13.52% / -19.41%.
- 2020-2026: default rule 7.34% / -15.84% against SPY 13.29% / -33.81%.

## What the test shows

- Volatility targeting does what the paper says on risk: realized volatility lands right on the 10% target (10.22% against 19.51% for SPY), maximum drawdown is cut by more than half (-26.51% against -55.88%), and rolling one-year volatility of volatility drops from 6.28% to 1.58%.
- Crisis protection is clear: in 2008 the default rule lost 14.01% (max drawdown -16.43%) against SPY's -37.29% (-48.21% drawdown); in 2020 its max drawdown was -15.84% against SPY's -33.90%.
- Costs are modest even with daily resizing (about 0.16 percentage points a year, with exposure turnover of about 2.7x a year). Adding a 5-percentage-point rebalance deadband cuts trade count by 91% (from 5,806 to 526) while slightly improving net return and drawdown.
- Allowing up to 2x leverage (`maxLev=200`) adds almost nothing after margin interest (5.80% against 5.74% a year, same -26.51% max drawdown and 0.39 Sharpe), because SPY volatility spends relatively little time below 10%.
- Even with better downside risk (Sortino 0.93 against 0.76), the strategy stays tightly tied to US equities (0.89 daily / 0.91 monthly correlation to SPY) and gives up over two percentage points of annual return to buy-and-hold SPY.

## Our view

This is a genuinely useful risk-management principle, and we use volatility caps across all three of EGP's funds. As a standalone equity strategy, however, volatility-targeted SPY is still a single-asset equity beta stream with a modest risk-adjusted return (0.39 simulated Sharpe net of cash rates) and does not add value within our strategy set for The Aggressive Fund. We feel our Genesis algorithm achieves the intended risk/return objectives more comprehensively.

## To run

Requires RealTest and a Norgate Data US stocks/ETF subscription (with Norgate Data Updater running). Open `RejectedIdea8.rts`, run Import (creates `RejectedIdea8.rtd`), then run Test. Never run it with `-orders`.

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.
