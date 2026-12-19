---
near_miss: "NM-0106"
symbol: "CookingCat"
contract: "0x7b32B708D5a393410be807e59DaeAB4F1252BecD"
detected_at: "2026-12-02T19:15:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 42/26=1.62 (need >=2)"
margin_diff: -0.385
margin_diff_pct: -19.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.301
max_drawdown_pct: 0.0
chg_30m_pct: 20.741
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.899
hypothetical_outcome: "WIN"
smart_wallet_count: 16
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0106 CookingCat

Coin: [[CookingCat-7b32becd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 42/26=1.62 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +114% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 1.26 (need >=0.82)
- [[Rule F3]] PASS: liq $35,538 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 42/26=1.62 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.49 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.301%, max drawdown 0.0%, 30m change 20.741%, first touch TP, hypothetical exit TP 18.899% → WIN
