---
near_miss: "NM-3312"
symbol: "Pilly"
contract: "0xFc9e041d770d4235c77E8c75e4C8c6f0CCBBCcfd"
detected_at: "2026-12-21T23:09:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/50=1.34 (need >=2)"
margin_diff: -0.66
margin_diff_pct: -33.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.543
max_drawdown_pct: 0.0
chg_30m_pct: 30.397
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 36.779
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3312 Pilly

Coin: [[Pilly-fc9eccfd]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/50=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +163% (need +50..+300), 1h +163% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $36,702 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/50=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.61 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 39.543%, max drawdown 0.0%, 30m change 30.397%, first touch TP, hypothetical exit TP 36.779% → WIN
