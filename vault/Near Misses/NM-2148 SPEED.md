---
near_miss: "NM-2148"
symbol: "SPEED"
contract: "0x87C3Effb1a82A4aDbC5e7F22b801A1F08e9146D2"
detected_at: "2026-12-19T04:53:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/64=1.17 (need >=2)"
margin_diff: -0.828
margin_diff_pct: -41.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.075
max_drawdown_pct: 0.0
chg_30m_pct: 24.075
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.618
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2148 SPEED

Coin: [[SPEED-87c346d2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/64=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +180% (need +50..+300), 1h +180% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $39,433 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/64=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.075%, max drawdown 0.0%, 30m change 24.075%, first touch TP, hypothetical exit TP 21.618% → WIN
