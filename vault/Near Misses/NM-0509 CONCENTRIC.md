---
near_miss: "NM-0509"
symbol: "CONCENTRIC"
contract: "0xdA042C1b108D17Cab9C245B55bAd524ddA9c9cc7"
detected_at: "2026-12-12T17:07:15-05:00"
failed_check: "F1"
failed_detail: "5m +510% (need +50..+300), 1h +510% (need <= +3500)"
margin_diff: 210.0
margin_diff_pct: 70.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.928
max_drawdown_pct: 0.0
chg_30m_pct: 1.928
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.09
hypothetical_outcome: "LOSS"
smart_wallet_count: 26
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0509 CONCENTRIC

Coin: [[CONCENTRIC-da049cc7]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +510% (need +50..+300), 1h +510% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +510% (need +50..+300), 1h +510% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $23,551 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 58/28=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.928%, max drawdown 0.0%, 30m change 1.928%, first touch neither, hypothetical exit F6_TIME -0.09% → LOSS
