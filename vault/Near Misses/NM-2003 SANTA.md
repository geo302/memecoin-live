---
near_miss: "NM-2003"
symbol: "SANTA"
contract: "0xcEDF7CEEdF91cC9FDf14367c014DDAcB3648E7bA"
detected_at: "2026-12-18T21:56:34-05:00"
failed_check: "F4"
failed_detail: "buys/sells 114/71=1.61 (need >=2)"
margin_diff: -0.394
margin_diff_pct: -19.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.383
max_drawdown_pct: 0.0
chg_30m_pct: 9.383
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 7.217
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2003 SANTA

Coin: [[SANTA-cedfe7ba]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 114/71=1.61 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +289% (need +50..+300), 1h +601% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.49 (need >=0.82)
- [[Rule F3]] PASS: liq $26,792 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 114/71=1.61 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.383%, max drawdown 0.0%, 30m change 9.383%, first touch neither, hypothetical exit F6_TIME 7.217% → WIN
