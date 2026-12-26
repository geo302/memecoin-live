---
near_miss: "NM-3064"
symbol: "POPCAT"
contract: "0x18A0E92D869D07fb504fcC3c96adcACDc4DE31Aa"
detected_at: "2026-12-21T06:59:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/71=1.21 (need >=2)"
margin_diff: -0.789
margin_diff_pct: -39.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.548
max_drawdown_pct: 0.0
chg_30m_pct: 7.548
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.419
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3064 POPCAT

Coin: [[POPCAT-18a031aa]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/71=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +204% (need +50..+300), 1h +204% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $39,253 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/71=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.548%, max drawdown 0.0%, 30m change 7.548%, first touch neither, hypothetical exit F6_TIME 5.419% → WIN
