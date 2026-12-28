---
near_miss: "NM-3672"
symbol: "Clint"
contract: "0x549475c0F64F4AB09498f11abc40A0e2B793A936"
detected_at: "2026-12-22T21:23:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/53=1.25 (need >=2)"
margin_diff: -0.755
margin_diff_pct: -37.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 48.405
max_drawdown_pct: 0.0
chg_30m_pct: 42.649
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 25.618
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3672 Clint

Coin: [[Clint-5494a936]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/53=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +153% (need +50..+300), 1h +153% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $36,252 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/53=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 48.405%, max drawdown 0.0%, 30m change 42.649%, first touch TP, hypothetical exit TP 25.618% → WIN
