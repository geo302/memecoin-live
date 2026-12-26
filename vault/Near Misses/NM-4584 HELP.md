---
near_miss: "NM-4584"
symbol: "HELP"
contract: "0xB8a5DaD2074B8b688ac5c598a6E0D1d130D80c9A"
detected_at: "2026-12-25T03:29:25-05:00"
failed_check: "F4"
failed_detail: "buys/sells 77/60=1.28 (need >=2)"
margin_diff: -0.717
margin_diff_pct: -35.85
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.731
max_drawdown_pct: 0.0
chg_30m_pct: 35.364
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 34.024
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4584 HELP

Coin: [[HELP-b8a50c9a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 77/60=1.28 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +196% (need +50..+300), 1h +196% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $40,865 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 77/60=1.28 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.66 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.731%, max drawdown 0.0%, 30m change 35.364%, first touch TP, hypothetical exit TP 34.024% → WIN
