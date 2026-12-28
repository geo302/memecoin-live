---
near_miss: "NM-4958"
symbol: "CUBAN"
contract: "0xc409e798143af4E121d67358a1CEb35040A10A58"
detected_at: "2026-12-26T01:47:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 66/51=1.29 (need >=2)"
margin_diff: -0.706
margin_diff_pct: -35.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.112
max_drawdown_pct: 0.0
chg_30m_pct: 9.112
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.951
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4958 CUBAN

Coin: [[CUBAN-c4090a58]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 66/51=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +196% (need +50..+300), 1h +196% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $40,326 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 66/51=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.48 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 9.112%, max drawdown 0.0%, 30m change 9.112%, first touch neither, hypothetical exit F6_TIME 6.951% → WIN
