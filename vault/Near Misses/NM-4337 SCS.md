---
near_miss: "NM-4337"
symbol: "SCS"
contract: "0x6D2d138BcF5A7471c8248e15F4198aEC1726913d"
detected_at: "2026-12-24T13:27:44-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/56=1.34 (need >=2)"
margin_diff: -0.661
margin_diff_pct: -33.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.386
max_drawdown_pct: 0.0
chg_30m_pct: 0.386
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.602
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4337 SCS

Coin: [[SCS-6d2d913d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/56=1.34 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +211% (need +50..+300), 1h +211% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.97 (need >=0.82)
- [[Rule F3]] PASS: liq $41,191 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/56=1.34 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.65 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.386%, max drawdown 0.0%, 30m change 0.386%, first touch neither, hypothetical exit F6_TIME -1.602% → LOSS
