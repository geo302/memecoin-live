---
near_miss: "NM-1053"
symbol: "BROK"
contract: "0xB89624B058945A8E3d8FF6A83eCdeA9053d58967"
detected_at: "2026-12-16T08:05:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/69=1.10 (need >=2)"
margin_diff: -0.899
margin_diff_pct: -44.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.524
max_drawdown_pct: 0.0
chg_30m_pct: 8.559
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.409
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1053 BROK

Coin: [[BROK-b8968967]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/69=1.10 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +200% (need +50..+300), 1h +200% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $35,897 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/69=1.10 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.524%, max drawdown 0.0%, 30m change 8.559%, first touch neither, hypothetical exit F6_TIME 6.409% → WIN
