---
near_miss: "NM-3929"
symbol: "this user"
contract: "0xE269361195Cf3C0d3ba0e59DDbbD46e58949EE1B"
detected_at: "2026-12-23T13:29:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/60=1.13 (need >=2)"
margin_diff: -0.867
margin_diff_pct: -43.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 68.649
max_drawdown_pct: 0.0
chg_30m_pct: 68.649
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 55.469
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3929 thisuser

Coin: [[thisuser-e269ee1b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/60=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +107% (need +50..+300), 1h +107% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.05 (need >=0.82)
- [[Rule F3]] PASS: liq $34,318 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/60=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 68.649%, max drawdown 0.0%, 30m change 68.649%, first touch TP, hypothetical exit TP 55.469% → WIN
