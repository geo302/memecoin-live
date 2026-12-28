---
near_miss: "NM-3298"
symbol: "Pilly"
contract: "0x42fAC9445913D5f44B095b7673B26F2dA5B8876C"
detected_at: "2026-12-21T22:19:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/56=1.14 (need >=2)"
margin_diff: -0.857
margin_diff_pct: -42.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.58
max_drawdown_pct: 0.0
chg_30m_pct: 34.58
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.992
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3298 Pilly

Coin: [[Pilly-42fa876c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/56=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +137% (need +50..+300), 1h +137% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $35,841 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/56=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.58%, max drawdown 0.0%, 30m change 34.58%, first touch TP, hypothetical exit TP 22.992% → WIN
