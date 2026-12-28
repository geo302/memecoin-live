---
near_miss: "NM-1901"
symbol: "AGI"
contract: "0x554fB7740eB8B695F326b42C5f5d17667a061cfA"
detected_at: "2026-12-18T16:36:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 95/60=1.58 (need >=2)"
margin_diff: -0.417
margin_diff_pct: -20.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -2.566
chg_30m_pct: -0.265
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -2.24
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1901 AGI

Coin: [[AGI-554f1cfa]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 95/60=1.58 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +89.57% (need +50..+300), 1h +616% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.64 (need >=0.82)
- [[Rule F3]] PASS: liq $26,067 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 95/60=1.58 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.8 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -2.566%, 30m change -0.265%, first touch neither, hypothetical exit F6_TIME -2.24% → LOSS
