---
near_miss: "NM-3825"
symbol: "Life"
contract: "0xcA7e7264f18423cD692eF3b9B2718A5b68a13054"
detected_at: "2026-12-23T06:50:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 63/50=1.26 (need >=2)"
margin_diff: -0.74
margin_diff_pct: -37.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.777
max_drawdown_pct: 0.0
chg_30m_pct: 25.777
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.286
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3825 Life

Coin: [[Life-ca7e3054]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 63/50=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +188% (need +50..+300), 1h +188% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $38,709 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 63/50=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.39 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.777%, max drawdown 0.0%, 30m change 25.777%, first touch TP, hypothetical exit TP 23.286% → WIN
