---
near_miss: "NM-4352"
symbol: "freshnet"
contract: "0x929b20fFDD13307c58C069CCd47261D1AcCb65d4"
detected_at: "2026-12-24T14:19:21-05:00"
failed_check: "F4"
failed_detail: "buys/sells 55/48=1.15 (need >=2)"
margin_diff: -0.854
margin_diff_pct: -42.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 56.729
max_drawdown_pct: 0.0
chg_30m_pct: 56.729
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.457
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4352 freshnet

Coin: [[freshnet-929b65d4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 55/48=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +121% (need +50..+300), 1h +121% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $34,366 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 55/48=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 56.729%, max drawdown 0.0%, 30m change 56.729%, first touch TP, hypothetical exit TP 32.457% → WIN
