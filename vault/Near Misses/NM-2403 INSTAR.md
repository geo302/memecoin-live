---
near_miss: "NM-2403"
symbol: "INSTAR"
contract: "0x0DCcCC451457497f9fc087Ef485a81Fd04C44D50"
detected_at: "2026-12-19T17:13:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 72/66=1.09 (need >=2)"
margin_diff: -0.909
margin_diff_pct: -45.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 23.16
max_drawdown_pct: 0.0
chg_30m_pct: 23.16
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 20.721
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2403 INSTAR

Coin: [[INSTAR-0dcc4d50]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 72/66=1.09 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +186% (need +50..+300), 1h +186% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $39,571 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 72/66=1.09 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 23.16%, max drawdown 0.0%, 30m change 23.16%, first touch TP, hypothetical exit TP 20.721% → WIN
