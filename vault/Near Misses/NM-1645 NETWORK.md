---
near_miss: "NM-1645"
symbol: "NETWORK"
contract: "0x34B38B80Ed525a3664476162afEd1f1177A4b53C"
detected_at: "2026-12-18T01:24:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/56=1.45 (need >=2)"
margin_diff: -0.554
margin_diff_pct: -27.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -7.82
chg_30m_pct: -0.368
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.341
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1645 NETWORK

Coin: [[NETWORK-34b3b53c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/56=1.45 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +266% (need +50..+300), 1h +618% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.25 (need >=0.82)
- [[Rule F3]] PASS: liq $25,000 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/56=1.45 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -7.82%, 30m change -0.368%, first touch neither, hypothetical exit F6_TIME -2.341% → LOSS
