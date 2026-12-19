---
near_miss: "NM-2096"
symbol: "CLAV"
contract: "0xf703917f5dC797C45c59D0f7d60a484eD486B03c"
detected_at: "2026-12-19T02:25:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 103/68=1.51 (need >=2)"
margin_diff: -0.485
margin_diff_pct: -24.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.853
max_drawdown_pct: 0.0
chg_30m_pct: 9.853
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.677
hypothetical_outcome: "WIN"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2096 CLAV

Coin: [[CLAV-f703b03c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 103/68=1.51 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +96.35% (need +50..+300), 1h +556% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.49 (need >=0.82)
- [[Rule F3]] PASS: liq $26,093 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 103/68=1.51 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.52 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.853%, max drawdown 0.0%, 30m change 9.853%, first touch neither, hypothetical exit F6_TIME 7.677% → WIN
