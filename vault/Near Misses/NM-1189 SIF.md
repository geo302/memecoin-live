---
near_miss: "NM-1189"
symbol: "SIF"
contract: "0xD0A40029bBb1dE20BAF866D5b2F29b5908dDbF87"
detected_at: "2026-12-16T18:54:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 92/94=0.98 (need >=2)"
margin_diff: -1.021
margin_diff_pct: -51.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.353
max_drawdown_pct: 0.0
chg_30m_pct: 24.353
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.891
hypothetical_outcome: "WIN"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1189 SIF

Coin: [[SIF-d0a4bf87]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 92/94=0.98 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +173% (need +50..+300), 1h +173% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $33,710 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 92/94=0.98 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.353%, max drawdown 0.0%, 30m change 24.353%, first touch TP, hypothetical exit TP 21.891% → WIN
