---
near_miss: "NM-1683"
symbol: "CatFi"
contract: "0x71B69341ad1Aa105167bed4bc4F68C45ea38DCC2"
detected_at: "2026-12-18T04:04:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 96/81=1.19 (need >=2)"
margin_diff: -0.815
margin_diff_pct: -40.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.361
max_drawdown_pct: 0.0
chg_30m_pct: 7.361
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.235
hypothetical_outcome: "WIN"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1683 CatFi

Coin: [[CatFi-71b6dcc2]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 96/81=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +253% (need +50..+300), 1h +253% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $40,492 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 96/81=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.361%, max drawdown 0.0%, 30m change 7.361%, first touch neither, hypothetical exit F6_TIME 5.235% → WIN
