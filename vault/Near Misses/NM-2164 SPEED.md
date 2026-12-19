---
near_miss: "NM-2164"
symbol: "SPEED"
contract: "0x467968FE9B5339425037875EdE4eAbe0C5ba8F0A"
detected_at: "2026-12-19T05:30:39-05:00"
failed_check: "F4"
failed_detail: "buys/sells 96/96=1.00 (need >=2)"
margin_diff: -1.0
margin_diff_pct: -50.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.828
max_drawdown_pct: 0.0
chg_30m_pct: 3.828
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.772
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2164 SPEED

Coin: [[SPEED-46798f0a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 96/96=1.00 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +220% (need +50..+300), 1h +220% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $42,036 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 96/96=1.00 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.11 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.828%, max drawdown 0.0%, 30m change 3.828%, first touch neither, hypothetical exit F6_TIME 1.772% → WIN
