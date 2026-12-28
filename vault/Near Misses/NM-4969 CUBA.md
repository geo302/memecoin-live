---
near_miss: "NM-4969"
symbol: "CUBA"
contract: "0x81D0BD1C5a409F5Ff3b9C96eb811d37d3ba2304c"
detected_at: "2026-12-26T02:19:57-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/62=1.29 (need >=2)"
margin_diff: -0.71
margin_diff_pct: -35.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.764
max_drawdown_pct: -0.978
chg_30m_pct: -0.978
tp_before_sl: false
hypothetical_exit: "BREAKEVEN"
hypothetical_pnl_pct: -2.938
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4969 CUBA

Coin: [[CUBA-81d0304c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/62=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +249% (need +50..+300), 1h +249% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $43,812 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/62=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.54 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.764%, max drawdown -0.978%, 30m change -0.978%, first touch neither, hypothetical exit BREAKEVEN -2.938% → LOSS
