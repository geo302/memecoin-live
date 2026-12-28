---
near_miss: "NM-1640"
symbol: "CHIBINEKO"
contract: "0xdF5755507568333eFf22C9caAaAdAbc89077A8a6"
detected_at: "2026-12-18T00:54:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 87/89=0.98 (need >=2)"
margin_diff: -1.022
margin_diff_pct: -51.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.541
max_drawdown_pct: 0.0
chg_30m_pct: 6.541
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 4.432
hypothetical_outcome: "WIN"
smart_wallet_count: 22
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1640 CHIBINEKO

Coin: [[CHIBINEKO-df57a8a6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 87/89=0.98 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +187% (need +50..+300), 1h +187% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $36,437 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 87/89=0.98 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.541%, max drawdown 0.0%, 30m change 6.541%, first touch neither, hypothetical exit F6_TIME 4.432% → WIN
