---
near_miss: "NM-3612"
symbol: "KISHU"
contract: "0xE4C8EcCBC04983a8f2f0b6aFc5F55b4d63781d92"
detected_at: "2026-12-22T17:30:04-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/60=1.27 (need >=2)"
margin_diff: -0.733
margin_diff_pct: -36.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.97
max_drawdown_pct: 0.0
chg_30m_pct: 11.97
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.753
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3612 KISHU

Coin: [[KISHU-e4c81d92]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/60=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +214% (need +50..+300), 1h +214% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $42,020 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/60=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.47 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.97%, max drawdown 0.0%, 30m change 11.97%, first touch neither, hypothetical exit TIME_30M 9.753% → WIN
