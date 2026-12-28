---
near_miss: "NM-4289"
symbol: "RUDOLPH"
contract: "0x082F4b1De20B7975be2D0e28fD14D2A3cbeC753F"
detected_at: "2026-12-24T10:17:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/65=1.12 (need >=2)"
margin_diff: -0.877
margin_diff_pct: -43.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.985
max_drawdown_pct: 0.0
chg_30m_pct: 13.985
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 11.728
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4289 RUDOLPH

Coin: [[RUDOLPH-082f753f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/65=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +232% (need +50..+300), 1h +232% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $43,505 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/65=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.985%, max drawdown 0.0%, 30m change 13.985%, first touch neither, hypothetical exit TIME_30M 11.728% → WIN
