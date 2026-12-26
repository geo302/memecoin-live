---
near_miss: "NM-4160"
symbol: "curveball"
contract: "0xa45Db3A278b44C6946D50536a68b968A7233FF44"
detected_at: "2026-12-24T03:22:15-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/44=1.41 (need >=2)"
margin_diff: -0.591
margin_diff_pct: -29.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 34.851
max_drawdown_pct: 0.0
chg_30m_pct: 34.851
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.909
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4160 curveball

Coin: [[curveball-a45dff44]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/44=1.41 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +181% (need +50..+300), 1h +181% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.88 (need >=0.82)
- [[Rule F3]] PASS: liq $39,367 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/44=1.41 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.7 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 34.851%, max drawdown 0.0%, 30m change 34.851%, first touch TP, hypothetical exit TP 18.909% → WIN
