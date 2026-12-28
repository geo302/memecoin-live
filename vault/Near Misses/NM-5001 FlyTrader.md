---
near_miss: "NM-5001"
symbol: "FlyTrader"
contract: "0xA081FB26E1133D4E511b9af0f518ADFB60688668"
detected_at: "2026-12-26T04:33:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/66=1.33 (need >=2)"
margin_diff: -0.667
margin_diff_pct: -33.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.24
max_drawdown_pct: 0.0
chg_30m_pct: 12.24
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.017
hypothetical_outcome: "WIN"
smart_wallet_count: 38
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-5001 FlyTrader

Coin: [[FlyTrader-a0818668]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/66=1.33 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +242% (need +50..+300), 1h +242% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.99 (need >=0.82)
- [[Rule F3]] PASS: liq $43,643 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/66=1.33 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.66 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.24%, max drawdown 0.0%, 30m change 12.24%, first touch neither, hypothetical exit TIME_30M 10.017% → WIN
