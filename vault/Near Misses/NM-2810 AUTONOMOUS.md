---
near_miss: "NM-2810"
symbol: "AUTONOMOUS"
contract: "0x09ddD5107C4bd5aCE1A11BEa86eB81Cbb02F0b59"
detected_at: "2026-12-20T14:14:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/66=1.15 (need >=2)"
margin_diff: -0.848
margin_diff_pct: -42.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.093
max_drawdown_pct: 0.0
chg_30m_pct: 17.7
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.675
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2810 AUTONOMOUS

Coin: [[AUTONOMOUS-09dd0b59]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/66=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +165% (need +50..+300), 1h +165% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $38,023 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/66=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.093%, max drawdown 0.0%, 30m change 17.7%, first touch TP, hypothetical exit TP 19.675% → WIN
