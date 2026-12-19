---
near_miss: "NM-1925"
symbol: "SLOPOCRACY"
contract: "0xe05d67c6Bd634D1De554e6b08A42A3046364C74D"
detected_at: "2026-12-18T17:46:36-05:00"
failed_check: "F4"
failed_detail: "buys/sells 92/56=1.64 (need >=2)"
margin_diff: -0.357
margin_diff_pct: -17.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 1.876
max_drawdown_pct: 0.0
chg_30m_pct: 1.364
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -0.643
hypothetical_outcome: "LOSS"
smart_wallet_count: 25
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1925 SLOPOCRACY

Coin: [[SLOPOCRACY-e05dc74d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 92/56=1.64 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +225% (need +50..+300), 1h +632% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.73 (need >=0.82)
- [[Rule F3]] PASS: liq $26,763 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 92/56=1.64 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.02 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 1.876%, max drawdown 0.0%, 30m change 1.364%, first touch neither, hypothetical exit F6_TIME -0.643% → LOSS
