---
near_miss: "NM-5088"
symbol: "PEPE"
contract: "0xDfc7f21a7021911c4A7BC38E806338284C814ebD"
detected_at: "2026-12-26T09:55:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/60=1.33 (need >=2)"
margin_diff: -0.667
margin_diff_pct: -33.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -9.167
chg_30m_pct: -3.134
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -10.966
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5088 PEPE

Coin: [[PEPE-dfc74ebd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/60=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +261% (need +50..+300), 1h +261% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $45,028 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/60=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -9.167%, 30m change -3.134%, first touch SL, hypothetical exit STOP -10.966% → LOSS
