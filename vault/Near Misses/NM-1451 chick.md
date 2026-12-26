---
near_miss: "NM-1451"
symbol: "chick"
contract: "0x6ecE808bF4E581C290e212357c4ab53190FDf0BD"
detected_at: "2026-12-17T12:39:32-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/58=1.19 (need >=2)"
margin_diff: -0.81
margin_diff_pct: -40.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.71
max_drawdown_pct: 0.0
chg_30m_pct: 25.71
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.844
hypothetical_outcome: "WIN"
smart_wallet_count: 12
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1451 chick

Coin: [[chick-6ecef0bd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/58=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +163% (need +50..+300), 1h +163% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $36,463 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/58=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.71%, max drawdown 0.0%, 30m change 25.71%, first touch TP, hypothetical exit TP 18.844% → WIN
