---
near_miss: "NM-0500"
symbol: "ANT"
contract: "0x550D787AA4276C5a41A50804237c320AB3B859f3"
detected_at: "2026-12-12T15:49:41-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.82 (need >=0.82)"
margin_diff: -0.0
margin_diff_pct: -0.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 28
tags: ["near-miss", "failed/F2", "loss"]
---
# Near miss NM-0500 ANT

Coin: [[ANT-550d59f3]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.82 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +249% (need +50..+300), 1h +519% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $23,649 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 56/26=2.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
