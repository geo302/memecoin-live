---
near_miss: "NM-5106"
symbol: "Happyfeet"
contract: "0x8a85FF64Cf255ab8f5F313f11cAf6C2E157986e2"
detected_at: "2026-12-26T10:53:28-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/48=1.71 (need >=2)"
margin_diff: -0.292
margin_diff_pct: -14.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.885
max_drawdown_pct: 0.0
chg_30m_pct: 9.45
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.282
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5106 Happyfeet

Coin: [[Happyfeet-8a8586e2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/48=1.71 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +183% (need +50..+300), 1h +183% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $39,796 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/48=1.71 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.885%, max drawdown 0.0%, 30m change 9.45%, first touch neither, hypothetical exit F6_TIME 7.282% → WIN
