---
near_miss: "NM-1346"
symbol: "Binu"
contract: "0xc963BCDFdfEb56DA11b13bd0EaB8C646c5FCF6c7"
detected_at: "2026-12-17T06:14:12-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/69=1.17 (need >=2)"
margin_diff: -0.826
margin_diff_pct: -41.3
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 9.122
max_drawdown_pct: 0.0
chg_30m_pct: 9.122
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.961
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1346 Binu

Coin: [[Binu-c963f6c7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/69=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +229% (need +50..+300), 1h +229% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $39,209 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/69=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [top10 24.0%, hp no; not reported (non-blocking): GoPlus taxes]

## 30-minute tracking
status done, max gain 9.122%, max drawdown 0.0%, 30m change 9.122%, first touch neither, hypothetical exit F6_TIME 6.961% → WIN
