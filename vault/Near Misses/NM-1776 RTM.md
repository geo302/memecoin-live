---
near_miss: "NM-1776"
symbol: "RTM"
contract: "0x09Ad3bDa1886EcA04fA5E6601b48c6c54fBf0BD7"
detected_at: "2026-12-18T10:15:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 91/60=1.52 (need >=2)"
margin_diff: -0.483
margin_diff_pct: -24.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.444
max_drawdown_pct: -6.394
chg_30m_pct: -0.444
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.415
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1776 RTM

Coin: [[RTM-09ad0bd7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 91/60=1.52 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +274% (need +50..+300), 1h +628% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.73 (need >=0.82)
- [[Rule F3]] PASS: liq $25,715 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 91/60=1.52 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.76 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.444%, max drawdown -6.394%, 30m change -0.444%, first touch neither, hypothetical exit F6_TIME -2.415% → LOSS
