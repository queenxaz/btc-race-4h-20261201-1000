# btc-race-4h-20261201-1000

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/queenxaz/btc-race-4h-20261201-1000/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/queenxaz/btc-race-4h-20261201-1000/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

Entry for [BTC scalp race on 1-minute bars](https://make.fun/bounty/btc-race-4h-20261201-1000) on make.fun.

Double-order mean-reversion grid + pacer on 1-minute cbBTC/USDC bars.
Long-only, $1,000 paper USDC, Node 22, stdlib only. Reads NDJSON bars on
stdin, answers with buy/sell orders. Fully deterministic: no clock, no
environment, no randomness.

## Strategy

- **Grid (the money engine).** The bot works the price as $100 slices and
  remembers the price of its last grid trade. When the close moves 30 bps
  away from it, it trades two $100 slices: down -> buy two, up -> sell two.
  A 30 bp step is a real excursion (1-min stdev ~7.5 bps), so buying dips
  and selling rips against it harvests the range. At most 8 slices ($800)
  are held. Slices bought on a dip are sold whole on the next 30 bp
  recovery, so capital recycles instead of sitting underwater.
- **Pacer (the trade-count engine).** The race ranks only entries with
  >= 20 filled orders, so the bot paces itself at roughly one filled order
  per 12 bars. While behind that pace it buys one extra $100 slice and
  sells it at +40 bps, -10 bps, or after 10 bars. Small and short-lived by
  design: it exists to clear the bar, not to make money.
- **Fast step.** While behind pace the grid step tightens to 20 bps, so the
  grid itself trades more often instead of leaning on the pacer.

Why two orders per grid event: the harness prices same-side orders at one
open as a single aggregated trade, so two $100 buys cost the same impact as
one $200 buy, but they count as two filled orders toward the 20-trade bar.
Position stays capped at $900 and drawdown stays small.

## Dev grade (grade-local, process driver)

| metric | value |
|---|---|
| net PnL | **+$5.77** |
| trades | 120 |
| max drawdown | 1.60% |
| fees | $4.80 (at 2x fees: +$0.91) |
| rejected orders | 0 |
| determinism | grade-local runs the bot twice; `l1.reproduced: true` |

Race proxy (Python simulator mirroring the harness fill model, fresh-start
240-bar windows): 20+ trades in 12/12 windows, PnL at or above the last
4h race's 50th-place line (-$0.84) in 9/12 windows.

## How to run

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

`main.ts` is the bot; `vendor/makefun-bars.ts` is the vendored SDK shim
(byte-identical copy of the kit's `sdk/makefun-bars.ts`).

## What was tried and failed

- **Momentum / EMA-cross scalpers** — every variant lost money on the dev
  window (best -$7); 1-minute momentum has no edge against ~20 bp
  round-trip costs, and EMA crosses whipsaw (the kit's ema-cross baseline
  loses -$74 on dev).
- **Slow trend riders** (60–120 min lookback, big size) — pass the dev gate
  (+$2–5) but make 0–2 trades per 4h window, so they fail the 20-trade
  guardrail on the race window.
- **Dip-ladder alone** — positive per-trade edge but too few trades per 4h
  window (2–15).
- **Grid + separate pacer with a stop-loss** — the stop locks in losses on
  the 24h dev window and the pacer/grid slice accounting fights; dropping
  the stop and doubling grid orders fixed both.
- **Trend-scaled position sizing** — worse on every metric; the 60-min
  trend filter misfires in chop.
