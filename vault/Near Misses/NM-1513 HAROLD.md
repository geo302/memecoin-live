---
near_miss: "NM-1513"
symbol: "HAROLD"
contract: "0x820b6480A7A8C754DD316D6F24b2De944c89828E"
detected_at: "2026-12-17T16:14:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/74=1.16 (need >=2)"
margin_diff: -0.838
margin_diff_pct: -41.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.751
max_drawdown_pct: 0.0
chg_30m_pct: 18.057
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.32
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1513 HAROLD

Coin: [[HAROLD-820b828e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/74=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +174% (need +50..+300), 1h +174% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.04 (need >=0.82)
- [[Rule F3]] PASS: liq $37,086 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/74=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.751%, max drawdown 0.0%, 30m change 18.057%, first touch TP, hypothetical exit TP 20.32% → WIN
