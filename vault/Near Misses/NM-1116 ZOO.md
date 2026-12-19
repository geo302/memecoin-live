---
near_miss: "NM-1116"
symbol: "ZOO"
contract: "0x3E07B482B83604Fcc6250eF2F41fe0fc88A86D3c"
detected_at: "2026-12-16T13:36:02-05:00"
failed_check: "F4"
failed_detail: "buys/sells 75/60=1.25 (need >=2)"
margin_diff: -0.75
margin_diff_pct: -37.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.047
max_drawdown_pct: -8.75
chg_30m_pct: 8.047
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 5.907
hypothetical_outcome: "WIN"
smart_wallet_count: 24
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1116 ZOO

Coin: [[ZOO-3e076d3c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 75/60=1.25 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +158% (need +50..+300), 1h +158% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $31,902 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 75/60=1.25 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.38 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.047%, max drawdown -8.75%, 30m change 8.047%, first touch neither, hypothetical exit F6_TIME 5.907% → WIN
