---
near_miss: "NM-4070"
symbol: "LEAR"
contract: "0x9af809D097219c603142B20071644860Aa2A2824"
detected_at: "2026-12-23T22:36:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/60=1.27 (need >=2)"
margin_diff: -0.733
margin_diff_pct: -36.65
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.484
max_drawdown_pct: -10.901
chg_30m_pct: 18.868
tp_before_sl: false
hypothetical_exit: "STOP"
hypothetical_pnl_pct: -12.666
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4070 LEAR

Coin: [[LEAR-9af82824]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/60=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +232% (need +50..+300), 1h +232% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $41,854 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/60=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.46 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.484%, max drawdown -10.901%, 30m change 18.868%, first touch SL, hypothetical exit STOP -12.666% → LOSS
