---
near_miss: "NM-3795"
symbol: "CHIRPTO"
contract: "0x51288d70ed2944366d2a3650936BCcbe3c6aD6e1"
detected_at: "2026-12-23T04:50:09-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/58=1.31 (need >=2)"
margin_diff: -0.69
margin_diff_pct: -34.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.605
max_drawdown_pct: 0.0
chg_30m_pct: 27.732
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.732
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3795 CHIRPTO

Coin: [[CHIRPTO-5128d6e1]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/58=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +198% (need +50..+300), 1h +198% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $39,451 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/58=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.58 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 35.605%, max drawdown 0.0%, 30m change 27.732%, first touch TP, hypothetical exit TP 19.732% → WIN
