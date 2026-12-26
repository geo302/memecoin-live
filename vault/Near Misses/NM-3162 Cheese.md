---
near_miss: "NM-3162"
symbol: "Cheese"
contract: "0x3499203C4A80EC5fdE0C268BCDA807003582b410"
detected_at: "2026-12-21T13:17:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 69/60=1.15 (need >=2)"
margin_diff: -0.85
margin_diff_pct: -42.5
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.056
max_drawdown_pct: 0.0
chg_30m_pct: 12.056
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.837
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3162 Cheese

Coin: [[Cheese-3499b410]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 69/60=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +121% (need +50..+300), 1h +121% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $34,688 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 69/60=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.056%, max drawdown 0.0%, 30m change 12.056%, first touch neither, hypothetical exit TIME_30M 9.837% → WIN
