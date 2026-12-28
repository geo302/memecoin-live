---
near_miss: "NM-1447"
symbol: "chick"
contract: "0x10a24FF4Ed3d660642ECC5A6095510EdF30f38dD"
detected_at: "2026-12-17T12:26:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 94/58=1.62 (need >=2)"
margin_diff: -0.379
margin_diff_pct: -18.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 26
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1447 chick

Coin: [[chick-10a238dd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 94/58=1.62 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +78.72% (need +50..+300), 1h +584% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.62 (need >=0.82)
- [[Rule F3]] PASS: liq $25,481 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 94/58=1.62 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.86 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
