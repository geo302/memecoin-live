---
near_miss: "NM-3501"
symbol: "Grinch"
contract: "0xa5a2120Dff034bf140667141b9d0fCC66687E535"
detected_at: "2026-12-22T09:53:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/87=1.01 (need >=2)"
margin_diff: -0.989
margin_diff_pct: -49.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -4.56
chg_30m_pct: -4.56
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -6.45
hypothetical_outcome: "LOSS"
smart_wallet_count: 37
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-3501 Grinch

Coin: [[Grinch-a5a2e535]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/87=1.01 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +240% (need +50..+300), 1h +240% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $40,949 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/87=1.01 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -4.56%, 30m change -4.56%, first touch neither, hypothetical exit F6_TIME -6.45% → LOSS
