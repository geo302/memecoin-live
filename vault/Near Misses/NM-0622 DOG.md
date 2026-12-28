---
near_miss: "NM-0622"
symbol: "DOG"
contract: "0x5BfAeCe7cbAb864e5776608cfee3018Fb816be86"
detected_at: "2026-12-13T10:06:28-05:00"
failed_check: "F1"
failed_detail: "5m +497% (need +50..+300), 1h +497% (need <= +3500)"
margin_diff: 197.0
margin_diff_pct: 65.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.712
max_drawdown_pct: -0.513
chg_30m_pct: 8.712
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.559
hypothetical_outcome: "WIN"
smart_wallet_count: 28
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0622 DOG

Coin: [[DOG-5bfabe86]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +497% (need +50..+300), 1h +497% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +497% (need +50..+300), 1h +497% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $23,571 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 56/27=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.01 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.712%, max drawdown -0.513%, 30m change 8.712%, first touch neither, hypothetical exit F6_TIME 6.559% → WIN
