---
near_miss: "NM-1770"
symbol: "RTM"
contract: "0x7924A60E02b84F7AfE7d1CDA5877f12e167A1bea"
detected_at: "2026-12-18T09:57:14-05:00"
failed_check: "F4"
failed_detail: "buys/sells 62/54=1.15 (need >=2)"
margin_diff: -0.852
margin_diff_pct: -42.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 21.281
max_drawdown_pct: 0.0
chg_30m_pct: 21.281
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 18.88
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1770 RTM

Coin: [[RTM-79241bea]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 62/54=1.15 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +147% (need +50..+300), 1h +147% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.91 (need >=0.82)
- [[Rule F3]] PASS: liq $34,526 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 62/54=1.15 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 21.281%, max drawdown 0.0%, 30m change 21.281%, first touch TP, hypothetical exit TP 18.88% → WIN
