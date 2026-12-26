---
near_miss: "NM-4963"
symbol: "CUBAN"
contract: "0xA9A99E92a3B351811CC24481E818a6a03a2EA981"
detected_at: "2026-12-26T01:59:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 59/46=1.28 (need >=2)"
margin_diff: -0.717
margin_diff_pct: -35.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 54.248
max_drawdown_pct: -8.734
chg_30m_pct: 54.248
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 44.438
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4963 CUBAN

Coin: [[CUBAN-a9a9a981]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 59/46=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +188% (need +50..+300), 1h +188% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $39,710 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 59/46=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.42 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 54.248%, max drawdown -8.734%, 30m change 54.248%, first touch TP, hypothetical exit TP 44.438% → WIN
