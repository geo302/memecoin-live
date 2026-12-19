---
near_miss: "NM-1747"
symbol: "KUMAMON"
contract: "0x58f807b99e5032E464E463A3E876dD9Bc8e2B024"
detected_at: "2026-12-18T08:36:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/57=1.53 (need >=2)"
margin_diff: -0.474
margin_diff_pct: -23.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -7.464
chg_30m_pct: -6.025
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -7.886
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1747 KUMAMON

Coin: [[KUMAMON-58f8b024]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/57=1.53 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +275% (need +50..+300), 1h +638% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.26 (need >=0.82)
- [[Rule F3]] PASS: liq $25,202 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/57=1.53 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.32 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -7.464%, 30m change -6.025%, first touch neither, hypothetical exit F6_TIME -7.886% → LOSS
