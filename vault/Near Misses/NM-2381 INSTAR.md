---
near_miss: "NM-2381"
symbol: "INSTAR"
contract: "0x8a6a42a8de04812EcA6d4B43A69fEf21f8C3E673"
detected_at: "2026-12-19T16:10:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/77=1.21 (need >=2)"
margin_diff: -0.792
margin_diff_pct: -39.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.689
max_drawdown_pct: -5.014
chg_30m_pct: 3.689
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.636
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2381 INSTAR

Coin: [[INSTAR-8a6ae673]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/77=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +198% (need +50..+300), 1h +198% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.18 (need >=0.82)
- [[Rule F3]] PASS: liq $40,362 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/77=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.6 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.689%, max drawdown -5.014%, 30m change 3.689%, first touch neither, hypothetical exit F6_TIME 1.636% → WIN
