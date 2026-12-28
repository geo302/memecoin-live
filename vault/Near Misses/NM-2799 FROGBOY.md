---
near_miss: "NM-2799"
symbol: "FROGBOY"
contract: "0x5166f36eEBb9959f05e71BB5E643151D33989Dc7"
detected_at: "2026-12-20T13:40:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/61=1.11 (need >=2)"
margin_diff: -0.885
margin_diff_pct: -44.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 24.964
max_drawdown_pct: 0.0
chg_30m_pct: 10.058
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.489
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2799 FROGBOY

Coin: [[FROGBOY-51669dc7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/61=1.11 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +138% (need +50..+300), 1h +138% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $35,819 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/61=1.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 24.964%, max drawdown 0.0%, 30m change 10.058%, first touch TP, hypothetical exit TP 22.489% → WIN
