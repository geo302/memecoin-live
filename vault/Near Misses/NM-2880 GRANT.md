---
near_miss: "NM-2880"
symbol: "GRANT"
contract: "0xa31964ca48241252168609811a7CADCA7A5EAB7D"
detected_at: "2026-12-20T17:33:27-05:00"
failed_check: "F4"
failed_detail: "buys/sells 152/128=1.19 (need >=2)"
margin_diff: -0.812
margin_diff_pct: -40.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.873
max_drawdown_pct: -0.116
chg_30m_pct: -0.116
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.094
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2880 GRANT

Coin: [[GRANT-a319ab7d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 152/128=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +222% (need +50..+300), 1h +960% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.81 (need >=0.82)
- [[Rule F3]] PASS: liq $32,340 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 152/128=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.18 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.873%, max drawdown -0.116%, 30m change -0.116%, first touch neither, hypothetical exit F6_TIME -2.094% → LOSS
