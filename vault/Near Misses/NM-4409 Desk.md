---
near_miss: "NM-4409"
symbol: "Desk"
contract: "0x2bB03b9289C6c308BFE0031f76bBE505EA353DEd"
detected_at: "2026-12-24T17:25:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/61=1.23 (need >=2)"
margin_diff: -0.77
margin_diff_pct: -38.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.374
max_drawdown_pct: 0.0
chg_30m_pct: 8.374
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.228
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4409 Desk

Coin: [[Desk-2bb03ded]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/61=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +217% (need +50..+300), 1h +217% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $41,870 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/61=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.374%, max drawdown 0.0%, 30m change 8.374%, first touch neither, hypothetical exit F6_TIME 6.228% → WIN
