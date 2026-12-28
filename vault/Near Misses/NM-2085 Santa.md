---
near_miss: "NM-2085"
symbol: "Santa"
contract: "0x97172176aDCaEAF7B87802989b254C26a1B95400"
detected_at: "2026-12-19T01:46:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 115/77=1.49 (need >=2)"
margin_diff: -0.506
margin_diff_pct: -25.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -2.991
chg_30m_pct: -2.991
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.912
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-2085 Santa

Coin: [[Santa-97175400]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 115/77=1.49 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +63.49% (need +50..+300), 1h +649% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.62 (need >=0.82)
- [[Rule F3]] PASS: liq $27,860 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 115/77=1.49 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -2.991%, 30m change -2.991%, first touch neither, hypothetical exit F6_TIME -4.912% → LOSS
