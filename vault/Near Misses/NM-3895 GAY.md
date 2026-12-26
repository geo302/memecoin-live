---
near_miss: "NM-3895"
symbol: "GAY"
contract: "0xf667f2F84A73403706528431FdeCeD4738da7602"
detected_at: "2026-12-23T11:30:03-05:00"
failed_check: "F4"
failed_detail: "buys/sells 79/60=1.32 (need >=2)"
margin_diff: -0.683
margin_diff_pct: -34.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 16.257
max_drawdown_pct: 0.0
chg_30m_pct: 16.257
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 13.955
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3895 GAY

Coin: [[GAY-f6677602]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 79/60=1.32 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +253% (need +50..+300), 1h +253% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $42,433 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 79/60=1.32 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 16.257%, max drawdown 0.0%, 30m change 16.257%, first touch neither, hypothetical exit TIME_30M 13.955% → WIN
