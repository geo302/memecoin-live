---
near_miss: "NM-2390"
symbol: "INSTAR"
contract: "0x42a2CD6439bf7eD9183FDfB8ABd86a43c815054B"
detected_at: "2026-12-19T16:37:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 124/84=1.48 (need >=2)"
margin_diff: -0.524
margin_diff_pct: -26.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 120515653746.154
max_drawdown_pct: 0.0
chg_30m_pct: 120515653746.154
tp_before_sl: true
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2390 INSTAR

Coin: [[INSTAR-42a2054b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 124/84=1.48 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +179% (need +50..+300), 1h +851% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.75 (need >=0.82)
- [[Rule F3]] PASS: liq $31,283 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 124/84=1.48 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 120515653746.154%, max drawdown 0.0%, 30m change 120515653746.154%, first touch TP, hypothetical exit F6_TIME -1.98% → LOSS
