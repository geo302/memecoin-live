---
near_miss: "NM-1047"
symbol: "TITS"
contract: "0x5EE27a07DA8974eda5E76E12d3F8C22BE4D3bA7B"
detected_at: "2026-12-16T06:54:31-05:00"
failed_check: "F4"
failed_detail: "buys/sells 85/76=1.12 (need >=2)"
margin_diff: -0.882
margin_diff_pct: -44.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.042
max_drawdown_pct: 0.0
chg_30m_pct: 22.042
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.625
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1047 TITS

Coin: [[TITS-5ee2ba7b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 85/76=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +150% (need +50..+300), 1h +150% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.00 (need >=0.82)
- [[Rule F3]] PASS: liq $32,702 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 85/76=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.042%, max drawdown 0.0%, 30m change 22.042%, first touch TP, hypothetical exit TP 19.625% → WIN
