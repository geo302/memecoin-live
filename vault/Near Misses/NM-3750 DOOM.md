---
near_miss: "NM-3750"
symbol: "DOOM"
contract: "0xe44feaaa57b6d71D0ec80528B9CF0173F4a9c4D5"
detected_at: "2026-12-23T01:59:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/48=1.29 (need >=2)"
margin_diff: -0.708
margin_diff_pct: -35.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 40.114
max_drawdown_pct: 0.0
chg_30m_pct: 40.114
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.88
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3750 DOOM

Coin: [[DOOM-e44fc4d5]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/48=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +175% (need +50..+300), 1h +175% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $38,007 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/48=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 40.114%, max drawdown 0.0%, 30m change 40.114%, first touch TP, hypothetical exit TP 23.88% → WIN
