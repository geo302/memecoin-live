---
near_miss: "NM-1792"
symbol: "CHEPE"
contract: "0xd82905100079560C6f30F257559D11D23c45Ae83"
detected_at: "2026-12-18T11:22:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 89/60=1.48 (need >=2)"
margin_diff: -0.517
margin_diff_pct: -25.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -17.102
chg_30m_pct: -2.261
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -13.555
hypothetical_outcome: "LOSS"
smart_wallet_count: 26
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1792 CHEPE

Coin: [[CHEPE-d829ae83]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 89/60=1.48 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +277% (need +50..+300), 1h +660% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.67 (need >=0.82)
- [[Rule F3]] PASS: liq $26,686 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 89/60=1.48 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.64 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -17.102%, 30m change -2.261%, first touch SL, hypothetical exit STOP -13.555% → LOSS
