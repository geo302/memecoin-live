---
near_miss: "NM-0684"
symbol: "ANT"
contract: "0xAc18A320E2b428f36B2c620d7C035c147cEF84De"
detected_at: "2026-12-14T01:53:20-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/49=1.65 (need >=2)"
margin_diff: -0.347
margin_diff_pct: -17.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.322
max_drawdown_pct: 0.0
chg_30m_pct: 4.202
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.138
hypothetical_outcome: "WIN"
smart_wallet_count: 30
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0684 ANT

Coin: [[ANT-ac1884de]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/49=1.65 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +85.73% (need +50..+300), 1h +584% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.44 (need >=0.82)
- [[Rule F3]] PASS: liq $25,243 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/49=1.65 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.75 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.322%, max drawdown 0.0%, 30m change 4.202%, first touch neither, hypothetical exit F6_TIME 2.138% → WIN
