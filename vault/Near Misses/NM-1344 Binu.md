---
near_miss: "NM-1344"
symbol: "Binu"
contract: "0x1534fdb523Fb89Be92c7Dd50A6a4b7F69dd82261"
detected_at: "2026-12-17T06:07:17-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/77=1.21 (need >=2)"
margin_diff: -0.792
margin_diff_pct: -39.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.264
max_drawdown_pct: 0.0
chg_30m_pct: 9.264
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.1
hypothetical_outcome: "WIN"
smart_wallet_count: 26
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1344 Binu

Coin: [[Binu-15342261]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/77=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +185% (need +50..+300), 1h +185% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $36,222 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/77=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.264%, max drawdown 0.0%, 30m change 9.264%, first touch neither, hypothetical exit F6_TIME 7.1% → WIN
