# Rejected idea #10: Adaptive Asset Allocation (AAA)

A RealTest script that tests Adaptive Asset Allocation, the monthly asset allocation method of Adam Butler, Michael Philbrick and Rodrigo Gordillo (ReSolve Asset Management): hold the five of ten global asset-class ETFs with the strongest six-month momentum, weighted to the long-only minimum-variance portfolio using the last 60 trading days of volatility and correlation.

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.

All results below are SIMULATED backtests, not live trading, and are not a recommendation to buy or sell anything. Past performance is not a reliable indicator of future performance. Results will differ with other data vendors, universes, date ranges or cost assumptions.

## Files

- `RejectedIdea10.rts` - the RealTest script.
- `README.md` - this file.

## The idea

Butler, Philbrick and Gordillo ("Adaptive Asset Allocation: A Primer", 2015 revision, SSRN 2328254) argue that portfolios built from long-run average returns, risks and correlations are fragile, because those estimates are unstable over the horizons that matter to investors. Their alternative rebuilds the portfolio every month from recent data, combining three ingredients: momentum to choose assets, and recent volatility and correlation to weight them.

The rule tested here, on the last trading day of each month:

1. For each of 10 asset-class ETFs, compute momentum = close / close 126 trading days earlier - 1 (about six months).
2. Select the 5 ETFs with the highest momentum.
3. Estimate the covariance matrix of the selected ETFs' daily returns over the last 60 trading days.
4. Weight the selected ETFs as the long-only, fully invested minimum-variance portfolio (all weights at least 0%, summing to 100%).

The universe is SPY (US stocks), VGK (European stocks), EWJ (Japanese stocks), EEM (emerging market stocks), VNQ (US REITs), RWX (international REITs), IEF (US 7-10 year Treasuries), TLT (US 20+ year Treasuries), DBC (commodities) and GLD (gold).

The source leaves some choices open, so the script makes these:

- Momentum lookback: 126 trading days.
- Covariance window: 60 trading days, the window the paper uses for its volatility estimates.
- US REITs: VNQ. Commodities: DBC.
- The long-only minimum-variance weights are found by pairwise coordinate descent: starting from equal weights, weight is shifted between each pair of selected ETFs while it lowers portfolio variance and keeps both weights at or above zero, repeated over 40 sweeps of all pairs.
- Fills at the next day's open after the month-end signal, rather than at the month-end close.
- Positions are resized to their target weights each month, trading only the differences.

## Data

- Norgate Data US ETFs, daily bars, TotalReturn adjustment (dividends reinvested), plus the Fed Funds effective rate (%FFYE).
- USD account of USD 1,000,000, compounded. Idle cash earns Fed Funds minus 0.5%.
- The script imports from 2006-01-01 so momentum and covariance are available before the test starts on 2 July 2007. That is the first trading day after the June 2007 month-end, when RWX (listed December 2006) has more than 126 trading days of history, so every ETF's momentum uses actual ETF prices.

## Costs

Interactive Brokers fixed pricing for US stocks and ETFs:

- Commission is USD 0.005 per share, minimum USD 1, maximum 1% of trade value, per fill.
- Slippage is 0.05% of the fill price per fill.

## Switch

| Parameter | Values | Effect |
|---|---|---|
| wMode | 1 (default), 2 or 3 | weighting of the five selected ETFs: 1 = minimum variance (AAA), 2 = equal weight (control), 3 = inverse volatility (control) |
| topN | 1 to 10 (default 5) | number of ETFs selected by momentum (whole numbers) |
| momLen | 126 (default) | momentum lookback in trading days |
| covLen | 60 (default) | covariance and volatility window in trading days |
| costOn | 1 (default) or 0 | 1 = net of costs, 0 = before costs |
| commMult | 1 (default) or 2 | 2 = doubled commission |

`topN` can be any whole number from 1 to 10 for equal weighting (`wMode` = 2) and inverse-volatility weighting (`wMode` = 3). Inverse-volatility weighting divides each selected ETF's inverse volatility by the sum over all selected ETFs. Minimum-variance weighting (`wMode` = 1) is solved for five ETFs and always selects the top five, whatever `topN` is set to. All simulated results below use the default `topN` = 5.

Thanks to @HFTArchitecture for spotting an issue in how the script weighted the selected ETFs when topN was above five, which this version fixes.

## Expected results (SIMULATED)

All figures below are SIMULATED from RealTest over 2 July 2007 to 22 December 2026 (USD 1,000,000 starting equity, compounded; Sharpe is net of the Fed Funds risk-free rate %FFYE). NetProfit, ROR, MaxDD, MAR, Sharpe and Trades are from RealTest's summary rows. Volatility is RealTest's annualised volatility. The SPY row is taken from the SPY buy-and-hold equity curve in the same test.

| Variant | NetProfit | ROR | MaxDD | MAR | Sharpe | Volatility | Trades |
|---|---|---|---|---|---|---|---|
| AAA, minimum variance (default) | $4,271,660 | 8.90% | -23.93% | 0.37 | 0.77 | 9.60% | 733 |
| Top five, equal weight (wMode=2) | $4,509,075 | 9.12% | -27.09% | 0.34 | 0.64 | 12.49% | 1,155 |
| Top five, inverse volatility (wMode=3) | $4,592,382 | 9.21% | -22.95% | 0.40 | 0.71 | 11.17% | 1,168 |
| AAA, before costs (costOn=0) | $4,842,247 | 9.48% | -23.36% | 0.41 | 0.83 | 9.60% | 732 |
| AAA, commission doubled (commMult=2) | $4,197,795 | 8.83% | -23.99% | 0.37 | 0.77 | 9.60% | 731 |
| SPY buy and hold (benchmark) | $5,905,692 | 10.40% | -55.34% | | | 19.79% | |

By sub-period (SIMULATED daily equity, return a year / max drawdown):

- Jul 2007 - Dec 2009: AAA 11.34% / -14.15%, against equal-weight top five 9.95% / -27.09% and SPY -9.63% / -55.34%.
- 2010 - 2019: AAA 8.58% / -12.46%, against equal-weight top five 7.51% / -16.17% and SPY 13.47% / -19.37%.
- 2020 - Dec 2026: AAA 8.51% / -23.93%, against equal-weight top five 11.18% / -21.52% and SPY 14.04% / -33.75%.

## What the test shows

- The minimum-variance weighting did what the authors describe in equity bear markets. From the SPY peak on 9 October 2007 to the low on 9 March 2009, AAA gained 10.52% with a max drawdown of -10.91%, while the equal-weight top five lost 15.35% and SPY lost 54.92%. In the February-March 2020 sell-off (19 Feb to 23 Mar 2020) AAA lost 9.24%, against -13.12% for the equal-weight top five and -33.43% for SPY.
- Over the full window AAA's volatility was 9.60%, against 12.49% for the equal-weight top five and 19.79% for SPY, and its Sharpe ratio was 0.77, against 0.64 for the equal-weight top five. Its max drawdown was -23.93%, against -27.09% and -55.34%.
- The return was lower than simply holding SPY: 8.90% a year against 10.40%. The equal-weight and inverse-volatility controls returned slightly more (9.12% and 9.21% a year), so over this window the minimum-variance weighting mainly changed the risk profile rather than the return.
- The weakest stretch was 2022, when stocks and bonds fell together. AAA lost 20.26% in 2022, and its max drawdown of -23.93% ran from November 2021 to October 2022.
- Costs are modest with monthly resizing (about 0.6 percentage points a year: 9.48% before costs against 8.90% after).

## Our view

Adaptive Asset Allocation is a thoughtful way to build a diversified multi-asset portfolio, and in this test its minimum-variance weighting did reduce volatility and drawdowns compared with holding the same momentum winners in equal weights. For our purposes, though, it returned less than simply holding SPY over the full window, with only modest differences from its simpler weighting controls, and it does not add value within our strategy set for The Aggressive Fund. It is an interesting idea that may help many systematic traders, but we feel our Genesis algorithm achieves the intended risk/return objectives more comprehensively.

## To run

Requires RealTest and a Norgate Data US stocks/ETF subscription (with Norgate Data Updater running). Open `RejectedIdea10.rts`, run Import (creates `RejectedIdea10.rtd`), then run Test. Never run it with `-orders`.

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.
