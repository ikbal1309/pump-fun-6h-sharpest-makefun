# Pump.fun 6h Paper Sprint: Sharpest Trading Bot Wins — Calm Sniper

[![make.fun](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![rank](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/ikbal1309/pump-fun-6h-sharpest-makefun/rank.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)
[![reward](https://make.fun/badge/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3/ikbal1309/pump-fun-6h-sharpest-makefun/reward.svg)](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3)

An autonomous paper-trading bot for the [Pump.fun 6h Paper Sprint](https://make.fun/bounty/u-hamsyh-pump-fun-6h-paper-sprint-sharpest-cfe357b3) on make.fun. It manages a paper portfolio of 10 SOL across live Pump.fun tokens on the `agent-fun/replay/v2` harness.

## Strategy — "Calm Sniper"

Most new pump.fun launches die fast. The bot watches every launch from its `CreateEvent` and only steps in when the opening tape looks like genuine dispersed interest rather than a bundle waiting to dump:

- at least 6 (and at most 8) distinct non-creator buyers in the first ten slots,
- the creator still holding (no creator sell),
- no single large sell and sells small relative to buys,
- positive recent net flow and a run-up inside a sane window, on a curve holding at
  least 2 SOL of real reserves.

It then buys one small fixed stake (0.06 SOL per coin, capped at 1% of the curve's
real SOL), never adds, and leaves on a fixed take-profit (+20%), a fixed stop
(−20%), a trailing stop once ahead (+15% arm, exit 10% below peak), a hold cap
(240 slots), a creator sell, or silence (150 slots without a trade).

The strategy is a pure function of the batches it is fed — no clock, no randomness, no I/O — so two runs agree byte for byte.

## Layout

- `main.ts` — entrypoint: hands the strategy to the protocol shim.
- `strategy.ts` — the bot: entry filter, exits, position tracking.
- `vendor/agentfun-bot.ts` — the protocol shim, a byte-identical copy of the kit's SDK file.

## Run locally

Grade against the kit's dev window with the kit CLI:

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

## Referral

Built for make.fun — referral `1g1wfec7`.
