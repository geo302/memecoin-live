---
near_miss: "NM-1882"
symbol: "CHERNOBYL"
contract: "0x683458Ab6B10412C7072919b483b99D58f0ae53E"
detected_at: "2026-12-18T15:38:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/53=1.64 (need >=2)"
margin_diff: -0.358
margin_diff_pct: -17.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1882 CHERNOBYL

Coin: [[CHERNOBYL-6834e53e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/53=1.64 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +132% (need +50..+300), 1h +570% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.43 (need >=0.82)
- [[Rule F3]] PASS: liq $25,228 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/53=1.64 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.71 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
