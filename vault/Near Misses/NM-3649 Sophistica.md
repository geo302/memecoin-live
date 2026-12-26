---
near_miss: "NM-3649"
symbol: "Sophistica"
contract: "0xAda5E45aEc4caAB449E22990C7EDd1147cadF991"
detected_at: "2026-12-22T19:56:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 57/51=1.12 (need >=2)"
margin_diff: -0.882
margin_diff_pct: -44.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.723
max_drawdown_pct: 0.0
chg_30m_pct: 23.723
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.273
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3649 Sophistica

Coin: [[Sophistica-ada5f991]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 57/51=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +159% (need +50..+300), 1h +159% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $36,975 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 57/51=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.723%, max drawdown 0.0%, 30m change 23.723%, first touch TP, hypothetical exit TP 21.273% → WIN
