---
near_miss: "NM-1932"
symbol: "TRD"
contract: "0x18F9f25f27b851AA5eC5ACDd891E8698750f3FA8"
detected_at: "2026-12-18T18:10:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/63=1.21 (need >=2)"
margin_diff: -0.794
margin_diff_pct: -39.7
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 37.542
max_drawdown_pct: 0.0
chg_30m_pct: 37.542
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.112
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1932 TRD

Coin: [[TRD-18f93fa8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/63=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +213% (need +50..+300), 1h +213% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.90 (need >=0.82)
- [[Rule F3]] PASS: liq $40,342 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/63=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 37.542%, max drawdown 0.0%, 30m change 37.542%, first touch TP, hypothetical exit TP 22.112% → WIN
