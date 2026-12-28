---
near_miss: "NM-0533"
symbol: "Anticipate"
contract: "0xD5EbDeBcC2D7fb20e41eA44e9466A53054F1b39f"
detected_at: "2026-12-12T20:46:35-05:00"
failed_check: "F1"
failed_detail: "5m +537% (need +50..+300), 1h +537% (need <= +3500)"
margin_diff: 237.0
margin_diff_pct: 79.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.991
max_drawdown_pct: -0.447
chg_30m_pct: -0.447
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.418
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0533 Anticipate

Coin: [[Anticipate-d5ebb39f]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +537% (need +50..+300), 1h +537% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +537% (need +50..+300), 1h +537% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $24,034 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 64/32=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.991%, max drawdown -0.447%, 30m change -0.447%, first touch neither, hypothetical exit F6_TIME -2.418% → LOSS
