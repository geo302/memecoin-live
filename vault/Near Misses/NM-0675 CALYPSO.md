---
near_miss: "NM-0675"
symbol: "CALYPSO"
contract: "0x37ae1d643DBAD6DDe558B02A158800F0a42488eA"
detected_at: "2026-12-14T00:21:45-05:00"
failed_check: "F1"
failed_detail: "5m +629% (need +50..+300), 1h +629% (need <= +3500)"
margin_diff: 329.0
margin_diff_pct: 109.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.794
max_drawdown_pct: -2.998
chg_30m_pct: -0.176
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.153
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0675 CALYPSO

Coin: [[CALYPSO-37ae88ea]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +629% (need +50..+300), 1h +629% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +629% (need +50..+300), 1h +629% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.21 (need >=0.82)
- [[Rule F3]] PASS: liq $25,882 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 80/40=2.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.21 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.794%, max drawdown -2.998%, 30m change -0.176%, first touch neither, hypothetical exit F6_TIME -2.153% → LOSS
