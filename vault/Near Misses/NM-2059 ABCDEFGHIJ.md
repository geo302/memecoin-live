---
near_miss: "NM-2059"
symbol: "ABCDEFGHIJ"
contract: "0x55e20B87B7400644615A4416c2193F10489a3594"
detected_at: "2026-12-19T00:43:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/60=1.18 (need >=2)"
margin_diff: -0.817
margin_diff_pct: -40.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 20.513
max_drawdown_pct: 0.0
chg_30m_pct: 20.513
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 18.126
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2059 ABCDEFGHIJ

Coin: [[ABCDEFGHIJ-55e23594]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/60=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +180% (need +50..+300), 1h +180% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $39,174 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/60=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.29 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 20.513%, max drawdown 0.0%, 30m change 20.513%, first touch neither, hypothetical exit TIME_30M 18.126% → WIN
