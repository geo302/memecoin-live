---
near_miss: "NM-0942"
symbol: "Popcat"
contract: "0x2E8739F93148fA11a305D70448E204688bD5a131"
detected_at: "2026-12-15T23:13:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/61=1.25 (need >=2)"
margin_diff: -0.754
margin_diff_pct: -37.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.751
max_drawdown_pct: -2.69
chg_30m_pct: 9.751
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.578
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0942 Popcat

Coin: [[Popcat-2e87a131]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/61=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +182% (need +50..+300), 1h +182% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $35,449 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/61=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.33 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.751%, max drawdown -2.69%, 30m change 9.751%, first touch neither, hypothetical exit F6_TIME 7.578% → WIN
