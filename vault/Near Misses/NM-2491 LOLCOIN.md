---
near_miss: "NM-2491"
symbol: "LOLCOIN"
contract: "0x1DFeC16059991A9759bF8eAb2d2C96C02114eFBB"
detected_at: "2026-12-19T21:54:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 68/60=1.13 (need >=2)"
margin_diff: -0.867
margin_diff_pct: -43.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.087
max_drawdown_pct: -1.771
chg_30m_pct: 4.087
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.026
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2491 LOLCOIN

Coin: [[LOLCOIN-1dfeefbb]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 68/60=1.13 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +152% (need +50..+300), 1h +152% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $37,006 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 68/60=1.13 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.087%, max drawdown -1.771%, 30m change 4.087%, first touch neither, hypothetical exit F6_TIME 2.026% → WIN
