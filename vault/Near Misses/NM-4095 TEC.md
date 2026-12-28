---
near_miss: "NM-4095"
symbol: "TEC"
contract: "0x5336B259f96523E07361cD835a63A1b01aC7863E"
detected_at: "2026-12-23T23:53:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/62=1.23 (need >=2)"
margin_diff: -0.774
margin_diff_pct: -38.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 7.813
max_drawdown_pct: 0.0
chg_30m_pct: 0.175
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.809
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4095 TEC

Coin: [[TEC-5336863e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/62=1.23 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +198% (need +50..+300), 1h +198% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.10 (need >=0.82)
- [[Rule F3]] PASS: liq $39,750 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/62=1.23 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 7.813%, max drawdown 0.0%, 30m change 0.175%, first touch neither, hypothetical exit F6_TIME -1.809% → LOSS
