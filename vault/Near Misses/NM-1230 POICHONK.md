---
near_miss: "NM-1230"
symbol: "POICHONK"
contract: "0xDE5998686B222557F4ac3cC5a96b3b9B370e6853"
detected_at: "2026-12-16T22:14:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/69=1.06 (need >=2)"
margin_diff: -0.942
margin_diff_pct: -47.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.677
max_drawdown_pct: 0.0
chg_30m_pct: 5.935
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 3.837
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1230 POICHONK

Coin: [[POICHONK-de596853]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/69=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +157% (need +50..+300), 1h +157% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.89 (need >=0.82)
- [[Rule F3]] PASS: liq $33,649 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/69=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.677%, max drawdown 0.0%, 30m change 5.935%, first touch neither, hypothetical exit F6_TIME 3.837% → WIN
