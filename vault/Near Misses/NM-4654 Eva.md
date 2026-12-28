---
near_miss: "NM-4654"
symbol: "Eva"
contract: "0x44B1Ae1D14F95f6fCaf865C71b71FE5ba1ee2331"
detected_at: "2026-12-25T07:51:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 95/74=1.28 (need >=2)"
margin_diff: -0.716
margin_diff_pct: -35.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.264
max_drawdown_pct: 0.0
chg_30m_pct: 10.264
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.08
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4654 Eva

Coin: [[Eva-44b12331]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 95/74=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +245% (need +50..+300), 1h +245% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.20 (need >=0.82)
- [[Rule F3]] PASS: liq $44,887 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 95/74=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.77 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.264%, max drawdown 0.0%, 30m change 10.264%, first touch neither, hypothetical exit F6_TIME 8.08% → WIN
