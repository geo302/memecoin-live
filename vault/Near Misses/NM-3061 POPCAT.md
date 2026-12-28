---
near_miss: "NM-3061"
symbol: "POPCAT"
contract: "0x5b01B8Ca1b8c30250D7ec703201613fb365Fb358"
detected_at: "2026-12-21T06:51:08-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/61=1.23 (need >=2)"
margin_diff: -0.77
margin_diff_pct: -38.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.975
max_drawdown_pct: -5.375
chg_30m_pct: 3.975
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.916
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3061 POPCAT

Coin: [[POPCAT-5b01b358]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/61=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +218% (need +50..+300), 1h +218% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $40,064 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/61=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.28 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.975%, max drawdown -5.375%, 30m change 3.975%, first touch neither, hypothetical exit F6_TIME 1.916% → WIN
