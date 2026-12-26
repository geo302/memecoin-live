---
near_miss: "NM-3325"
symbol: "Pilly"
contract: "0x20F1Cdd5ecC82Dd3247E7d18ceD7512B7e09602b"
detected_at: "2026-12-21T23:39:50-05:00"
failed_check: "F4"
failed_detail: "buys/sells 59/50=1.18 (need >=2)"
margin_diff: -0.82
margin_diff_pct: -41.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.145
max_drawdown_pct: 0.0
chg_30m_pct: 34.145
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.488
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3325 Pilly

Coin: [[Pilly-20f1602b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 59/50=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +156% (need +50..+300), 1h +156% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $35,933 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 59/50=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.145%, max drawdown 0.0%, 30m change 34.145%, first touch TP, hypothetical exit TP 31.488% → WIN
