# ETF rotation ADJUSTED-SHADOW forward validation report

Generated: 2026-12-22T03:46:05.675Z
Target anchor (adjustment=all shadow-tracking decided): 2026-08-08

**ADJUSTED-SHADOW TRACKING - methodology evidence, not production clearance.** This track simulates the same two config variants under `adjustment=all` (dividend/distribution-adjusted bars) instead of the live `raw` default - it answers "would `adjustment=all` change forward results," not "does candidate-hold3 beat baseline-2 under the current production methodology" (see the separate raw-production forward-validation report for that - its own clock is untouched by this track). Does not by itself trigger any live or config change. Full decision plan: `docs/product/ROADMAP.md` Phase 2.

## Simulated window (fresh cash start, pinned to the anchor)
- baseline-2: 2026-08-10 to 2026-12-21 (94 trading days)
- candidate-hold3: 2026-08-10 to 2026-12-21 (94 trading days)
- Achieved start is 2 calendar day(s) after the target anchor (the anchor fell on a non-trading day; still no pre-anchor data included).

Both simulations start with pure cash and execute their first rebalance immediately on day one (isMonthlyRebalanceDate's "first simulated day" rule). The simulated window is pinned to never start earlier than the anchor (via runEtfRotationWindowAnalysis's simStartDateOverride) - pre-anchor price history is used only to warm up momentum/SMA indicators, never simulated or traded. This fixes a real bug caught in review before merge: an earlier version of this script let the simulation start wherever warmup happened to clear, which drifted 26 calendar days before the anchor and included pre-anchor performance in what was meant to be a forward-only read (see PR #31 review).

## Result (NEXT_OPEN)
| series | return% | maxDD% | trading days | rebalances |
|---|---|---|---|---|
| baseline-2 | -5.99 | -13.06 | 94 | 5 |
| candidate-hold3 | -6.28 | -12.27 | 94 | 5 |


## Benchmarks (same period, context)
- SPY buy & hold: -4.82%
- Equal-weight 5-ETF (approx. - simple average of individual price returns, not a whole-share rebalanced sim): -7.37%

## Decisions - baseline-2
- 2026-08-11 BUY QQQ - 6 sh @ $721.36 (~43.5% of equity)
- 2026-08-11 BUY SPY - 6 sh @ $770.48 (~46.5% of equity)
- 2026-09-02 SELL SPY - 6 sh @ $757.65 (~46.2% of equity)
- 2026-09-02 SELL QQQ - 6 sh @ $704.50 (~42.9% of equity)
- 2026-09-02 BUY QQQ - 6 sh @ $705.20 (~43.0% of equity)
- 2026-09-02 BUY SPY - 6 sh @ $758.41 (~46.2% of equity)
- 2026-10-02 SELL SPY - 6 sh @ $767.80 (~45.5% of equity)
- 2026-10-02 SELL QQQ - 6 sh @ $749.63 (~44.4% of equity)
- 2026-10-02 BUY QQQ - 6 sh @ $750.38 (~44.5% of equity)
- 2026-10-02 BUY SPY - 6 sh @ $768.56 (~45.6% of equity)
- 2026-11-03 SELL SPY - 6 sh @ $749.78 (~46.9% of equity)
- 2026-11-03 SELL QQQ - 6 sh @ $682.60 (~42.7% of equity)
- 2026-11-03 BUY SPY - 6 sh @ $750.54 (~46.9% of equity)
- 2026-11-03 BUY EFA - 46 sh @ $103.16 (~49.4% of equity)
- 2026-12-02 SELL SPY - 6 sh @ $735.18 (~46.8% of equity)
- 2026-12-02 SELL EFA - 46 sh @ $100.85 (~49.2% of equity)
- 2026-12-02 BUY SPY - 6 sh @ $735.92 (~46.8% of equity)

## Decisions - candidate-hold3
- 2026-08-11 BUY QQQ - 4 sh @ $721.36 (~29.0% of equity)
- 2026-08-11 BUY SPY - 4 sh @ $770.48 (~31.0% of equity)
- 2026-08-11 BUY EFA - 30 sh @ $107.86 (~32.5% of equity)
- 2026-09-02 SELL SPY - 4 sh @ $757.65 (~30.8% of equity)
- 2026-09-02 SELL QQQ - 4 sh @ $704.50 (~28.6% of equity)
- 2026-09-02 SELL EFA - 30 sh @ $106.02 (~32.3% of equity)
- 2026-09-02 BUY QQQ - 4 sh @ $705.20 (~28.6% of equity)
- 2026-09-02 BUY SPY - 4 sh @ $758.41 (~30.8% of equity)
- 2026-09-02 BUY EFA - 30 sh @ $106.12 (~32.3% of equity)
- 2026-10-02 SELL SPY - 4 sh @ $767.80 (~30.9% of equity)
- 2026-10-02 SELL QQQ - 4 sh @ $749.63 (~30.2% of equity)
- 2026-10-02 SELL EFA - 30 sh @ $103.02 (~31.1% of equity)
- 2026-10-02 BUY QQQ - 4 sh @ $750.38 (~30.2% of equity)
- 2026-10-02 BUY SPY - 4 sh @ $768.56 (~30.9% of equity)
- 2026-10-02 BUY EFA - 32 sh @ $103.12 (~33.2% of equity)
- 2026-11-03 SELL SPY - 4 sh @ $749.78 (~31.3% of equity)
- 2026-11-03 SELL QQQ - 4 sh @ $682.60 (~28.5% of equity)
- 2026-11-03 SELL EFA - 32 sh @ $103.06 (~34.4% of equity)
- 2026-11-03 BUY SPY - 4 sh @ $750.54 (~31.3% of equity)
- 2026-11-03 BUY EFA - 31 sh @ $103.16 (~33.4% of equity)
- 2026-11-03 BUY QQQ - 4 sh @ $683.28 (~28.5% of equity)
- 2026-12-02 SELL SPY - 4 sh @ $735.18 (~31.3% of equity)
- 2026-12-02 SELL QQQ - 4 sh @ $664.09 (~28.3% of equity)
- 2026-12-02 SELL EFA - 31 sh @ $100.85 (~33.3% of equity)
- 2026-12-02 BUY SPY - 4 sh @ $735.92 (~31.3% of equity)

## Pre-declared read criteria (written before any forward data existed)
- 0 rebalances: nothing to read yet.
- 1-2 rebalances (~1-2 months): report the numbers, informational only - too early for a promotion decision.
- 3+ rebalances (~3 months, matching the original estimate): candidate-hold3 is read as "holding up so far" only if BOTH (a) its max drawdown is not worse than baseline-2's, and (b) its return is not worse than baseline-2's by more than 5 percentage points. Either condition failing is a flagged concern worth more data/discussion, not an automatic rejection.
- Regardless of the read at any sample size: this is supplementary color on top of the already-completed historical multi-window validation (PR #27/#28), not a replacement for it. It does not by itself trigger promoting candidate-hold3 to DEFAULT_ETF_ROTATION_CONFIG - that stays a separate, explicit, user-approved step.

## Current read
5 rebalances since the anchor - candidate-hold3 holding up so far (maxDD not worse, return within 5pt tolerance of baseline-2).

**ADJUSTED-SHADOW TRACK**: this read is about candidate-hold3 vs baseline-2 UNDER adjustment=all specifically - it is not a read on production (raw) methodology, has its own separate clock from the raw-production track, and does not by itself trigger any live or config change.

## Caveats
- Adjustment=all Alpaca bars (dividend/distribution-adjusted) - this is the shadow/experimental track. The live production strategy and the raw-production forward-validation track both still use adjustment=raw; see docs/product/ROADMAP.md Phase 2 for the decision plan this is part of.
- The equal-weight benchmark above is an approximation (simple average of five individual price returns), not a whole-share rebalanced simulation like this strategy's own whole-window benchmark elsewhere in this repo.
- The simulated window is intentionally short and grows only by re-running this script later (each run re-fetches from a fresh anchor-sized window, so day counts are not directly comparable run-to-run the way the accumulating CSV log's rebalance_count column is).
- Small sample by construction - this only grows richer over repeated future runs of this script. See the pre-declared criteria above for how to read it at different sample sizes.
- This script performs no trades and touches no live/paper execution path - it only reads Alpaca's historical/current bars, the same as every other backtest script in this repo.
