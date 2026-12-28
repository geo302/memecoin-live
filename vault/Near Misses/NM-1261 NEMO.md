---
near_miss: "NM-1261"
symbol: "NEMO"
contract: "0x308E66155da09dbf7Ea25C616e9518D41Cf74eCc"
detected_at: "2026-12-17T00:36:07-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/55=1.16 (need >=2)"
margin_diff: -0.836
margin_diff_pct: -41.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 67.185
max_drawdown_pct: 0.0
chg_30m_pct: 67.185
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 53.966
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1261 NEMO

Coin: [[NEMO-308e4ecc]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/55=1.16 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +144% (need +50..+300), 1h +144% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.85 (need >=0.82)
- [[Rule F3]] PASS: liq $32,922 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/55=1.16 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 67.185%, max drawdown 0.0%, 30m change 67.185%, first touch TP, hypothetical exit TP 53.966% → WIN
