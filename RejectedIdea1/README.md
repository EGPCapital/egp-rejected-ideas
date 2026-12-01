# Rejected idea #1: Clenow's "time return" trend model on futures

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.

All figures below are SIMULATED backtest results (RealTest, Norgate Data), not live trading. Past performance is not a reliable indicator of future performance. Results will differ with other data, contract lists, date ranges or cost assumptions.

Files: `RejectedIdea1.rts` (the script). Running it writes `RejectedIdea1_results.csv`, `RejectedIdea1_trades.csv` and `RejectedIdea1_equity.csv` next to the script.

## The idea

Once a month, on the close of each market's first trading day of the month:

- go (or stay) LONG if the close is above the close 250 bars ago AND above the close 125 bars ago (roughly 12 and 6 months);
- go (or stay) SHORT if the close is below both;
- close an open position if either condition fails (a long exits if the close is below either level; a short exits if the close is above either level). Otherwise do nothing until next month.

Position size is set once, at entry, and held until exit (as in the book's source code):

  contracts = riskF x capital / (60-day standard deviation of daily price changes x point value).

Orders are placed on the signal-day close and filled at the next bar's open (RealTest default for EntrySetup / ExitRule), so no signal uses data that would not have been known at the time.

## Data

Norgate Data back-adjusted continuous futures (the `_CCB` symbols), daily bars. 81 contracts are imported (equity indices, bonds, currencies, energy, metals, agriculturals, softs, livestock); short-rate contracts ZQ, SR3, YIB, YIR and the mini-JGB SJB are imported but never traded (too costly per unit of risk). Indicators use data from 1998-01-01; the test runs 2003-01-02 to 2026-11-23.

Account currency AUD. Capital is a FIXED AUD 25m (`cap0` = `AccountSize`), not compounded: each position is sized from `cap0`, converted into the contract's own currency with Norgate XXXUSD FX rates. The FX series are imported with the `{//}` tag so that they do not add dates to the test calendar.

## Position scale

Clenow's book uses `riskF` = 0.001 (0.1% of capital per daily standard deviation). Across this 76-market universe that runs at about 42% annual volatility. This script uses `riskF` = 0.00024, which scales every position down by the same factor so the long + short portfolio runs at about 10% annual volatility. Signals, entries and exits are unchanged, and Sharpe does not depend on the scale. Set `riskF` to 0.001 to see the book's leverage.

## Costs

Interactive Brokers style micro-contract costs:

- Commission: USD 0.62 per micro contract = USD 6.20 per full-contract equivalent, per side, converted into the instrument currency. Positions are rounded to 0.1 contract (QtyRound 0.1), i.e. full contracts traded in micro-sized steps.
- Slippage: 1 tick per fill.
- Roll cost (charged by RealTest on Norgate roll dates): 2 ticks + 2 commissions per contract per roll.

Set the parameter `costOn` to 0 to see gross (cost-free) results.

## How to run

1. You need RealTest and a Norgate Data futures subscription, with Norgate Data Updater running.
2. Open `RejectedIdea1.rts` in RealTest. Run **Import** once; this builds `RejectedIdea1.rtd` (1998-01-01 to 2026-11-23).
3. Run **Test**. Never run it in Orders mode (-orders), and do not add it to a live book.
4. The default (`longOnly` = 0) is long + short. Set `longOnly` to 1 to run the long side only. Set `costOn` to 0 for gross (cost-free) results.

## How to read the results

RealTest's summary columns are what a user will see. The test is non-compounded (`Compounded: False`) with a constant AUD 25m starting equity (`AccountSize` = `cap0`), so in the summary row:

- ROR is the average annual return on AUD 25m
- MaxDD is the largest peak-to-trough loss as a percentage of the AUD 25m starting equity
- Sharpe, MAR, number of trades, PctWins and ProfitFactor are RealTest's own summary statistics

## Expected results (simulated)

Default long + short run (`longOnly` = 0, `costOn` = 1, `riskF` = 0.00024), 2 January 2003 to 23 November 2026, starting capital AUD 25m, not compounded. These are the figures from RealTest's summary row:

| Dates | Starting capital | ROR | MaxDD | MAR | Sharpe | Trades | PctWins | ProfitFactor |
|---|---|---|---|---|---|---|---|---|
| 2/1/03 - 23/11/26 | AUD 25m (Comp False) | 6.07% | -23.40% | 0.26 | 0.59 | 3,040 | 35.43% | 1.56 |

Results will differ slightly with later Norgate revisions.
