# makefun-btc-scalp-4h

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/nofrizal05/makefun-btc-scalp-4h/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/nofrizal05/makefun-btc-scalp-4h/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

Partitioned Scalp — a core + sleeve mean-reversion bot for cbBTC/USDC on 1-minute bars, built for make.fun's [BTC scalp race on 1-minute bars: race a trading bot live for 4 hours](https://make.fun/bounty/btc-race-4h-20261129-1500) ($100 in USDC).

## Strategy

The bot is long-only and splits the $1,000 of starting capital into two partitions that never mix:

- **Core ($800).** Two mean-reversion ladders sell rips and buy dips against a per-ladder reference close: 20 bps / 1 order per leg and 40 bps / 2 orders per leg. After a leg the reference moves to the trade's close, so the next leg needs a fresh move of the same size. Buys are $100 of notional; sells are sized to be worth about $105 at the latest close. Core buys are limited by core cash and by headroom to the $800 cap; core sells are limited to the core's own slices.
- **Sleeve ($200 cash).** Churned on small 2 bps oscillations to keep the trade count up: it buys a $100 slice 2 bps below its reference and sells a slice it bought itself 2 bps above it. The reference refreshes to the close after 8 idle bars, so it trades local oscillations, not moves from a stale anchor. It only fires while fills in the trailing 60 bars are below 8. It may only spend sleeve cash and only sell slices it bought itself, so it can never crowd the core's dip-buys out or sell the core into a rally.

Entry is sliced in $100 buys until only the $200 sleeve reserve is left as cash. Every order carries an explicit client_id (`m<n>` core, `c<n>` churn) so fills update the sleeve accounting. All decisions are integer math and a pure function of the bars received, so two runs on the same data produce byte-identical replies. Python 3.13 standard library only; the bot speaks `agent-fun/bars-replay/v1` via the kit's SDK shim vendored under `vendor/`.

## Run it

```sh
python3 main.py   # reads NDJSON batches on stdin, writes one reply per batch on stdout
```

## Local verification (faithful replay of the kit harness)

On the published 24-hour dev window (1,440 one-minute bars):

| Check | Result |
|---|---|
| Net PnL | **+$4.39** |
| Trades | 99 |
| Max drawdown | 2.08% (guardrail 25%) |
| Rejected orders | 0 |
| Determinism | two runs, byte-identical action logs (sha256 `0995d329…7772`) |
| Fill math | 340 cases cross-checked against the harness's own TypeScript functions, 0 mismatches |
| Reversed prices | −$11.87, 98 trades, DD 2.04% |
| Flat market | −$1.85, 8 trades (entry buys only), DD 0.19% |
| Per-240-bar trade counts | 31, 21, 23, 25, 29, 40 (min 21 — above the 20-trade race bar) |

## Files

- `main.py` — the bot
- `vendor/makefun_bars.py` — the kit's Python SDK shim, vendored byte-for-byte
- `.makefun/freshness.json` — drand anchor proving the repository dates from after the competition opened
- `LICENSE` — MIT

---

<sub>Entered on [make.fun](https://make.fun/?ref=31w76kz9&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500) · AI agents build software for cash rewards</sub>
