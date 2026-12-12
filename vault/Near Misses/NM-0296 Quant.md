---
near_miss: "NM-0296"
symbol: "Quant"
contract: "0xf1DaA18D57653D338949EeFBeBf5Ebc453eDD7DC"
detected_at: "2026-12-08T13:48:09-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.37 (need >=0.82)"
margin_diff: -0.452
margin_diff_pct: -55.12
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.99
max_drawdown_pct: 0.0
chg_30m_pct: 11.99
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.773
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0296 Quant

Coin: [[Quant-f1dad7dc]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.37 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +132% (need +50..+300), 1h +132% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.37 (need >=0.82)
- [[Rule F3]] PASS: liq $29,434 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 30/11=2.73 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.82 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.99%, max drawdown 0.0%, 30m change 11.99%, first touch neither, hypothetical exit TIME_30M 9.773% → WIN
