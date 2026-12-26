---
near_miss: "NM-2717"
symbol: "KIN3TIQ"
contract: "0x9eE2F000638fa42Bbab69e64eC4482b7CC94d3e4"
detected_at: "2026-12-20T10:05:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 135/110=1.23 (need >=2)"
margin_diff: -0.773
margin_diff_pct: -38.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 2.803
max_drawdown_pct: 0.0
chg_30m_pct: 2.318
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.292
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2717 KIN3TIQ

Coin: [[KIN3TIQ-9ee2d3e4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 135/110=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +223% (need +50..+300), 1h +1053% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.67 (need >=0.82)
- [[Rule F3]] PASS: liq $33,696 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 135/110=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 2.803%, max drawdown 0.0%, 30m change 2.318%, first touch neither, hypothetical exit F6_TIME 0.292% → WIN
