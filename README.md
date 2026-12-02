# makefun-stocks-race-24h-20261202

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/adeqaila/makefun-stocks-race-24h-20261202/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/adeqaila/makefun-stocks-race-24h-20261202/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

Dip-Ride + Drift Sleeve — a tokenized-stock trading bot for make.fun's 24-hour stocks race: it buys dips on NVDAX and TSLAX, rides the drift on QQQX and SPYX, and slices every leg into TWAP orders.

## Run it

```sh
PYTHONHASHSEED=0 python3 -P -s main.py
```

---
<sub>Entered on [make.fun](https://make.fun/?ref=n1arxkqj&utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>

## Strategy

**Dip-Ride + Drift Sleeve** (see `main.py` header for the full spec):

- **Core (NVDAX, TSLAX):** buy the dip — price crosses below its 120-bar EMA
  by 80 bps (NVDAX) / 30 bps (TSLAX) — at up to 50% of equity, then ride with
  a 400 bps trailing stop and a +500 bps take-profit. No new dip entries in
  the last 4 hours.
- **Drift sleeve (QQQX, SPYX):** 10% of equity each while the 240-bar drift
  is positive; exit on reversal or at bar 1200.
- **Execution:** every leg is sliced into 4–5 equal orders over consecutive
  bars (TWAP), which keeps fills near the signal price and clears the
  20-trade guardrail with margin.

## Verified dev-window results (exact harness fill model)

| Window | Net PnL | Trades | Max DD | PnL at 2x fees |
|---|---|---|---|---|
| 2026-12-01 (dev) | +$16.25 | 80 | 2.5% | +$12.83 |
| 2026-11-30 (prev dev) | +$15.22 | 32 | 1.4% | +$12.78 |

- The production `main.py` was run end-to-end over the real protocol and
  reproduces these numbers exactly on both windows (PnL, trades, DD, fees).
- Two runs of the production bot are byte-identical (determinism).
- Kit baselines on the same dev window all lose (momentum −$36.40,
  ema-cross −$64.77, rsi-bollinger −$31.87, adx-momentum −$54.51,
  buy-and-hold +$1.96, hold-cash $0).

## Files

- `main.py` — the bot (Python 3.13, stdlib only; deterministic, no network,
  no wall clock, no files, no environment reads).
- `vendor/makefun_bars.py` — byte-identical copy of the kit's Python SDK
  shim (excluded from authorship counts per the competition rules).

## Notes

- The bot was built and verified in `../work/` (exact replay engine,
  tournament grids, end-to-end protocol driver). See `../work/SESSION.md`
  and `../work/candidates.md` for the full grind record.
