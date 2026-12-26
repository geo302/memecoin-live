---
near_miss: "NM-4329"
symbol: "VAPOR"
contract: "0xf2A26e3FDdf7F0633b1fEfcCB52b75881558F4bb"
detected_at: "2026-12-24T13:07:18-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/55=1.33 (need >=2)"
margin_diff: -0.673
margin_diff_pct: -33.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.848
max_drawdown_pct: 0.0
chg_30m_pct: 3.848
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.792
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4329 VAPOR

Coin: [[VAPOR-f2a2f4bb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/55=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +218% (need +50..+300), 1h +218% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $42,035 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/55=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.59 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.848%, max drawdown 0.0%, 30m change 3.848%, first touch neither, hypothetical exit F6_TIME 1.792% → WIN
