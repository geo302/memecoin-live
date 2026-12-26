---
near_miss: "NM-0179"
symbol: "Kaonashi"
contract: "0x514565f5D7254884fA0AAae606C6F1CED0508777"
detected_at: "2026-12-06T07:13:28-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.205
margin_diff_pct: -25.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.48
max_drawdown_pct: 0.0
chg_30m_pct: 14.48
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.213
hypothetical_outcome: "WIN"
smart_wallet_count: 52
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0179 Kaonashi

Coin: [[Kaonashi-51458777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +122% (need +50..+300)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $20,244 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 87/41=2.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.86 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.48%, max drawdown 0.0%, 30m change 14.48%, first touch neither, hypothetical exit TIME_30M 12.213% → WIN
