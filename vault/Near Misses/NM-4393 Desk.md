---
near_miss: "NM-4393"
symbol: "Desk"
contract: "0xD4ED58F9F6A1e836C77A12b1f9742205e6AbD1CC"
detected_at: "2026-12-24T16:39:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/56=1.34 (need >=2)"
margin_diff: -0.661
margin_diff_pct: -33.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 33.998
max_drawdown_pct: 0.0
chg_30m_pct: 22.909
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.345
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4393 Desk

Coin: [[Desk-d4edd1cc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/56=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +254% (need +50..+300), 1h +254% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $43,727 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/56=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.53 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 33.998%, max drawdown 0.0%, 30m change 22.909%, first touch TP, hypothetical exit TP 31.345% → WIN
