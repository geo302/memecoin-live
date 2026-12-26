---
near_miss: "NM-4671"
symbol: "HELP"
contract: "0x430e293333C7f4214C137DE9075EDB9b44dd81a8"
detected_at: "2026-12-25T08:55:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 59/47=1.26 (need >=2)"
margin_diff: -0.745
margin_diff_pct: -37.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.346
max_drawdown_pct: 0.0
chg_30m_pct: 8.756
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.864
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4671 HELP

Coin: [[HELP-430e81a8]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 59/47=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +154% (need +50..+300), 1h +154% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.83 (need >=0.82)
- [[Rule F3]] PASS: liq $38,138 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 59/47=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.34 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.346%, max drawdown 0.0%, 30m change 8.756%, first touch TP, hypothetical exit TP 22.864% → WIN
