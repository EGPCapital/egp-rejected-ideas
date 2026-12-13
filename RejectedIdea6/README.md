# Rejected idea #6: "Frog in the Pan" momentum (S&P 500 stocks)

A RealTest script that tests the frog-in-the-pan (FIP) filter on momentum, as described by Da, Gurun and Warachka and packaged by Alpha Architect's Quantitative Momentum.

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.

All results below are SIMULATED backtests, not live trading, and are not a recommendation to buy or sell anything. Past performance is not a reliable indicator of future performance. Results will differ with other data vendors, universes, date ranges or cost assumptions.

## Files

- `RejectedIdea6.rts` - the RealTest script.
- `README.md` - this file.

## The idea

Da, Gurun and Warachka ("Frog in the Pan: Continuous Information and Momentum", Review of Financial Studies 27, 2014) argue that investors under-react to news that arrives in many small steps. Among last year's winners, stocks that gained a little on most days (continuous information) should keep outperforming; stocks that gained in a few big jumps should not. Wesley Gray and Jack Vogel of Alpha Architect built this into their Quantitative Momentum process. On the last trading day of Feb, May, Aug and Nov:

1. Momentum is the return from 12 months ago to 1 month ago (252 to 21 trading days back).
2. Information discreteness (ID) is the sign of that momentum times (share of down days minus share of up days) over the same window. A low ID means a smooth climb.
3. Take the top 10 percent of the universe by momentum, then keep the half with the lowest ID.
4. Hold the survivors at equal weight until the next rebalance.

The sources leave some choices open, so the script makes these:

- Universe: S&P 500 members on the signal date (Norgate historical constituents, so no survivorship bias). Alpha Architect uses the largest 1,000 US companies, so the top decile here is about 50 names and the smooth half about 25.
- Signals use the last close of the rebalance month; orders fill at the next open.
- A holding that is no longer selected, or has left the index, is sold at the next rebalance.
- No sector cap and no market filter.

## Data

- Norgate Data US stocks, daily data, S&P 500 Current & Past with historical index membership, plus SPY for the benchmark.
- Capital adjustment: fills are at as-traded prices and dividends are credited as cash.
- USD account of USD 1,000,000, compounded, no margin.
- The test runs from 3 January 2000 to 25 November 2026.

## Costs

Interactive Brokers fixed pricing for US stocks:

- Commission is USD 0.005 per share, minimum USD 1, maximum 1% of trade value, per fill.
- Slippage is 0.05% of the fill price per fill.

## Switch

| Parameter | Values | Effect |
|---|---|---|
| mode | 1 (default), 0 or 2 | 1 = smooth half of the winners (the rule), 0 = all top-decile winners, 2 = jumpy half of the winners (a control) |
| pos | 25 (default) | names held in modes 1 and 2 (mode 0 holds twice as many) |
| costOn | 1 (default) or 0 | 1 = net of costs, 0 = before costs |
| commMult | 1 (default) or 2 | 2 = doubled commission |

## Expected results (SIMULATED)

| Variant | Switch | NetProfit | ROR | MaxDD | MAR | Sharpe | Trades | PctWins |
|---|---|---|---|---|---|---|---|---|
| Smooth half (the rule) | mode 1 | USD 3073981 | 5.38% | -60.38% | 0.09 | 0.25 | 1535 | 54.07% |
| Smooth half, commission doubled | mode 1, commMult 2 | USD 3022972 | 5.33% | -60.41% | 0.09 | 0.25 | 1536 | 54.04% |
| All top-decile winners | mode 0 | USD 4562045 | 6.62% | -57.95% | 0.11 | 0.29 | 2411 | 54.83% |
| Jumpy half (control) | mode 2 | USD 7726952 | 8.44% | -57.13% | 0.15 | 0.36 | 1661 | 57.44% |

Figures are copied from RealTest's own summary rows (3 January 2000 to 25 November 2026, daily bars, USD 1,000,000). Sharpe is RealTest's, net of the risk-free rate. Average exposure was 99.2% (smooth half), so return on capital used is about 5.4%.

SPY buy and hold over the same dates (the Benchmark in the script, dividends credited as cash): about 6.7% a year with a maximum drawdown of about -50%. From the daily equity curves, Sharpe without a risk-free rate is 0.32 (smooth half), 0.37 (all winners), 0.45 (jumpy half) and 0.46 (SPY), and Sortino 0.45, 0.52, 0.63 and 0.65. By period (Sharpe without a risk-free rate, 2000-09 / 2010-19 / 2020-26): smooth half 0.06 / 0.58 / 0.47, all winners 0.04 / 0.58 / 0.63, jumpy half 0.08 / 0.55 / 0.83, SPY 0.05 / 0.90 / 0.73.

## How it compares with the author

- Da, Gurun and Warachka report, for 1927 to 2007 and a six-month holding period, momentum of 5.94% for continuous-information winners against -2.07% for discrete-information winners (as quoted by Alpha Architect, alphaarchitect.com/frog-in-the-pan-identifying-the-highest-quality-momentum-stocks). We did not reproduce that ordering: in this test the jumpy half beat the smooth half.
- Alpha Architect's published momentum figures (AAII handout, Factset, 1990 to March 2019, largest 1,000 US and international stocks, 50 stocks, quarterly rebalance at the end of Feb, May, Aug and Nov) show a CAGR of 15.97% and a Sharpe of 0.60 for plain top-decile momentum. We found no published figure for the FIP-filtered portfolio, so we cannot compare it directly. Our all-winners variant on S&P 500 stocks over 2000 to 2026 returned 6.6% a year with Sharpe 0.29. The universe (500 against 1,000 stocks), period (we start in 2000, which includes the 2000-02 and 2008-09 bear markets), and rebalance choices all differ.
- One public third-party test (QuanterLab, S&P 500, 2006 to 2025) also found the jumpy half doing better than the smooth half. We have not verified it.

## What the test shows

- 2000 to 2026: the smooth-half rule returned 5.38% a year with a maximum drawdown of -60.4%. Plain top-decile momentum returned 6.62% (-58.0%), the jumpy half 8.44% (-57.1%), and SPY about 6.7% (-50%).
- The filter did not add value here. The rule's Sharpe was below plain momentum's, and both were below the jumpy-half control.
- All three variants lost money in 2000 to 2009 (about -2.5%, -2.5% and -1.2% a year) and roughly matched each other in 2010 to 2019, so the differences between the variants come mostly from the 2000s and the post-2020 years.
- Costs are not the problem: doubling the commission moves the return from 5.38% to 5.33%.
- Each variant moves closely with the market (the smooth half's daily correlation with SPY is 0.78), so it behaves mostly like a concentrated large-cap equity exposure with deep drawdowns.

## Our view

This is an interesting idea that may help many systematic traders, and Alpha Architect has published its process openly. In our S&P 500 test, though, the smooth-climb filter did not improve on plain momentum, and for our own portfolio we feel our Genesis algorithm achieves the intended risk/return objectives more comprehensively, so we have not added it. A larger universe or a different period could give a different answer; this script is here so you can check.

## To run

1. You need RealTest and a Norgate Data subscription covering US stocks with historical index constituents, with Norgate Data Updater running.
2. Open `RejectedIdea6.rts`, run Import (this creates RejectedIdea6.rtd), then run Test. The figures above came from a Norgate capital-adjusted data file with the same S&P 500 history, ending 25 November 2026, so a fresh Import will extend past that date.
3. Do not run it with -orders. It is a research sample, not a live trading script.
