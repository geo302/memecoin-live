---
near_miss: "NM-0913"
symbol: "Cryptillio"
contract: "0xe540c72339ede88aCC8e063A4809A2b3289e9ee0"
detected_at: "2026-12-15T21:01:10-05:00"
failed_check: "F4"
failed_detail: "buys/sells 95/74=1.28 (need >=2)"
margin_diff: -0.716
margin_diff_pct: -35.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.858
max_drawdown_pct: 0.0
chg_30m_pct: 6.858
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.742
hypothetical_outcome: "WIN"
smart_wallet_count: 11
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0913 Cryptillio

Coin: [[Cryptillio-e5409ee0]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 95/74=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +188% (need +50..+300), 1h +188% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $35,440 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 95/74=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.858%, max drawdown 0.0%, 30m change 6.858%, first touch neither, hypothetical exit F6_TIME 4.742% → WIN
