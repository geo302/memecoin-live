---
near_miss: "NM-3314"
symbol: "Pilly"
contract: "0x1657f08384f9F8977DBFbb249e1452eBAbC68d7B"
detected_at: "2026-12-21T23:17:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/62=1.21 (need >=2)"
margin_diff: -0.79
margin_diff_pct: -39.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.795
max_drawdown_pct: 0.0
chg_30m_pct: 6.795
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.681
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3314 Pilly

Coin: [[Pilly-16578d7b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/62=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $35,570 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/62=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.795%, max drawdown 0.0%, 30m change 6.795%, first touch neither, hypothetical exit F6_TIME 4.681% → WIN
