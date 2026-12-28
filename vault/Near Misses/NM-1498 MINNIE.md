---
near_miss: "NM-1498"
symbol: "MINNIE"
contract: "0xabABBE60711e1Ac5E5f900b6f5af45d1b91C58b4"
detected_at: "2026-12-17T15:20:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/58=1.14 (need >=2)"
margin_diff: -0.862
margin_diff_pct: -43.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.925
max_drawdown_pct: 0.0
chg_30m_pct: 3.925
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.867
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1498 MINNIE

Coin: [[MINNIE-abab58b4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/58=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +127% (need +50..+300), 1h +127% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $33,808 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/58=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.14 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.925%, max drawdown 0.0%, 30m change 3.925%, first touch neither, hypothetical exit F6_TIME 1.867% → WIN
