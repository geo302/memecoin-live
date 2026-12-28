---
near_miss: "NM-3422"
symbol: "PILLY"
contract: "0xCa91762d0a90cEbC629B72F606C02Ca9B5ccA567"
detected_at: "2026-12-22T05:20:37-05:00"
failed_check: "F4"
failed_detail: "buys/sells 78/61=1.28 (need >=2)"
margin_diff: -0.721
margin_diff_pct: -36.05
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 54.591
max_drawdown_pct: 0.0
chg_30m_pct: 54.591
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 51.53
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3422 PILLY

Coin: [[PILLY-ca91a567]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 78/61=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +151% (need +50..+300), 1h +151% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.08 (need >=0.82)
- [[Rule F3]] PASS: liq $34,924 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 78/61=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.63 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 54.591%, max drawdown 0.0%, 30m change 54.591%, first touch TP, hypothetical exit TP 51.53% → WIN
