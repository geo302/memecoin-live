---
near_miss: "NM-1318"
symbol: "ADM"
contract: "0x5a7ACf269ffc6ECf0Eaf4FBb76FdE3F9Ec045122"
detected_at: "2026-12-17T04:40:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/61=1.25 (need >=2)"
margin_diff: -0.754
margin_diff_pct: -37.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 13.03
max_drawdown_pct: 0.0
chg_30m_pct: 13.03
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 10.792
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1318 ADM

Coin: [[ADM-5a7a5122]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/61=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +212% (need +50..+300), 1h +212% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $37,411 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/61=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 13.03%, max drawdown 0.0%, 30m change 13.03%, first touch neither, hypothetical exit TIME_30M 10.792% → WIN
