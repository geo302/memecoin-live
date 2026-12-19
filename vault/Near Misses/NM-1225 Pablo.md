---
near_miss: "NM-1225"
symbol: "Pablo"
contract: "0xdf82C355B386A816794D340c3bE8F874d614eAc7"
detected_at: "2026-12-16T21:53:33-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/60=1.12 (need >=2)"
margin_diff: -0.883
margin_diff_pct: -44.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 51.144
max_drawdown_pct: 0.0
chg_30m_pct: 51.144
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 21.785
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1225 Pablo

Coin: [[Pablo-df82eac7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/60=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +109% (need +50..+300), 1h +109% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $30,244 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/60=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.15 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 51.144%, max drawdown 0.0%, 30m change 51.144%, first touch TP, hypothetical exit TP 21.785% → WIN
