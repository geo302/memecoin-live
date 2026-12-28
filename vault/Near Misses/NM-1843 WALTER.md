---
near_miss: "NM-1843"
symbol: "WALTER"
contract: "0xD175b0B52bb1E5d3111F0AAB0C80c34544346199"
detected_at: "2026-12-18T13:45:45-05:00"
failed_check: "F4"
failed_detail: "buys/sells 94/57=1.65 (need >=2)"
margin_diff: -0.351
margin_diff_pct: -17.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -1.125
chg_30m_pct: -1.125
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.082
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1843 WALTER

Coin: [[WALTER-d1756199]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 94/57=1.65 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +167% (need +50..+300), 1h +630% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.59 (need >=0.82)
- [[Rule F3]] PASS: liq $26,410 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 94/57=1.65 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.89 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -1.125%, 30m change -1.125%, first touch neither, hypothetical exit F6_TIME -3.082% → LOSS
