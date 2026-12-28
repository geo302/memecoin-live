---
near_miss: "NM-3094"
symbol: "YOKAI"
contract: "0x722099e1ae5D602B8993370d408B5696e9146Fe3"
detected_at: "2026-12-21T09:14:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 103/83=1.24 (need >=2)"
margin_diff: -0.759
margin_diff_pct: -37.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -0.989
chg_30m_pct: -0.989
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.95
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3094 YOKAI

Coin: [[YOKAI-72206fe3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 103/83=1.24 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +298% (need +50..+300), 1h +298% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $44,556 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 103/83=1.24 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.56 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -0.989%, 30m change -0.989%, first touch neither, hypothetical exit F6_TIME -2.95% → LOSS
