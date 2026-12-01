# Rejected idea #2

Rob Carver's AFTS strategy 11 (trend + carry) on futures, as a standalone RealTest script.

This is a sample script to demonstrate the test as described. All care taken, but no responsibility accepted. Not financial advice.

All figures below are SIMULATED backtest results (RealTest, Norgate Data), not live trading, and are not a recommendation to buy or sell anything. Past performance is not a reliable indicator of future performance. Results will differ with other data vendors, contract lists, date ranges, roll schedules or cost assumptions.

## Files

- `RejectedIdea2.rts`: the script. The full description of the rules is in its Notes header.
- Running a test writes `RejectedIdea2_results.csv`, `RejectedIdea2_trades.csv` and `RejectedIdea2_equity.csv` next to the script.

## The idea

A continuous, volatility-scaled futures system, rebalanced daily with a 10% no-trade buffer:

- 60% trend: an equal mix of four EWMAC speeds (8/32, 16/64, 32/128, 64/256), each capped at +/-20, with FDM 1.13.
- 40% carry: realised roll yield (back-adjusted minus unadjusted 126-day change, 20-day average), capped at +/-20.
- Combined forecast 1.25 x (0.6 x trend + 0.4 x carry), capped at +/-20.
- Positions target 20% annual volatility with equal instrument weights and IDM 2.5. Signals on the close, fills at the next open.

## Data

- Norgate Data back-adjusted continuous futures (`_CCB`) plus the matching unadjusted series for carry, daily bars. The short-rate contracts ZQ, SR3, YIB, YIR and the mini-JGB SJB are imported but not traded.
- Indicators use data from 1998-01-01. The test runs 2003-01-02 to 2026-11-23.
- Account currency AUD. Fixed capital of AUD 25m (AccountSize = cap0), not compounded. FX conversion uses Norgate XXXUSD rates.

## Costs and filters (Parameters section)

| Parameter | Value | Meaning |
|---|---|---|
| `costModel` | 1 (default) | Micro (IB style): USD 0.62 per micro (USD 6.20 per full-contract equivalent), 1 tick slippage, roll 2 ticks + 2 commissions |
| | 2 | Standard: USD 2.50 per full contract, 0.5 tick slippage, roll 1 tick + 2 commissions |
| | 0 | Gross (no costs) |
| `filt` | 0 (default) | No Carver cost filters |
| | 1 | Carver filters built from micro costs |
| | 2 | Carver filters built from standard costs |

Commissions are in USD and converted into the instrument currency. Positions are sized in 0.1-contract steps. The filter lists were built from Nov 2023 to Nov 2026 average costs and applied to the whole sample, a mild look-ahead in rule and instrument selection only (not in the forecasts).

## Expected results (RealTest summary row, SIMULATED)

Norgate data as imported on 2 December 2026, test 2003-01-02 to 2026-11-23, AUD 25m fixed capital. The default run is micro costs, no filters (`costModel` 1, `filt` 0).

| Variant | Switches | NetProfit | Comp | ROR | MaxDD | MAR | Sharpe | Trades | PctWins |
|---|---|---|---|---|---|---|---|---|---|
| Micro costs, no filters (default) | costModel 1, filt 0 | AUD 55,439,404 | False | 9.28% | -30.44% | 0.30 | 0.62 | 204,982 | 39.62% |

The other variants (micro filtered 1/1, standard unfiltered 2/0, standard filtered 2/2, gross 0/0) are run by changing the switches above.

How to read the summary row:

- The test is not compounded and starts with AUD 25m, so ROR is the average annual return on AUD 25m and MaxDD is the largest peak-to-trough loss as a percentage of AUD 25m.
- Trades is large because the position is resized every time it moves outside the 10% buffer, and RealTest records every reduction or close of a position as a trade row. Most rows are small "reduce position" trades at the edge of the buffer, not full round trips.

## To run

1. Requires RealTest and a Norgate Data futures subscription (Norgate Data Updater running).
2. Open `RejectedIdea2.rts` and run Import (this creates `RejectedIdea2.rtd`).
3. Run Test. Change `costModel` and `filt` in the Parameters section to see the variants.

Do not run it with `-orders` and do not add it to a live book.
