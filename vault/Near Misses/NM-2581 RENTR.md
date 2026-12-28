---
near_miss: "NM-2581"
symbol: "RENTR"
contract: "0xe69709ac8c5A16fD48879dCFBcfbD2f5F48Af7cB"
detected_at: "2026-12-20T02:40:47-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/72=1.06 (need >=2)"
margin_diff: -0.944
margin_diff_pct: -47.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.335
max_drawdown_pct: 0.0
chg_30m_pct: 10.335
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.15
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2581 RENTR

Coin: [[RENTR-e697f7cb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/72=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +137% (need +50..+300), 1h +137% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.03 (need >=0.82)
- [[Rule F3]] PASS: liq $35,747 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/72=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.335%, max drawdown 0.0%, 30m change 10.335%, first touch neither, hypothetical exit F6_TIME 8.15% → WIN
