---
near_miss: "NM-4423"
symbol: "JellyJelly"
contract: "0xd9cD9ce32D5459ea1a8cC15aF130872504655FCa"
detected_at: "2026-12-24T18:07:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/72=0.99 (need >=2)"
margin_diff: -1.014
margin_diff_pct: -50.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.569
max_drawdown_pct: 0.0
chg_30m_pct: 6.569
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.459
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4423 JellyJelly

Coin: [[JellyJelly-d9cd5fca]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/72=0.99 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +157% (need +50..+300), 1h +157% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.16 (need >=0.82)
- [[Rule F3]] PASS: liq $37,606 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/72=0.99 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.13 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.569%, max drawdown 0.0%, 30m change 6.569%, first touch neither, hypothetical exit F6_TIME 4.459% → WIN
