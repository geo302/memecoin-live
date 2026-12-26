---
near_miss: "NM-3617"
symbol: "KISHU"
contract: "0x48FeB1195A79b86d9a0655e5a9CF14989C0b3216"
detected_at: "2026-12-22T17:46:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 64/54=1.19 (need >=2)"
margin_diff: -0.815
margin_diff_pct: -40.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 31.557
max_drawdown_pct: 0.0
chg_30m_pct: 31.557
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.891
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3617 KISHU

Coin: [[KISHU-48fe3216]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 64/54=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +109% (need +50..+300), 1h +109% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.06 (need >=0.82)
- [[Rule F3]] PASS: liq $33,798 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 64/54=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.43 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 31.557%, max drawdown 0.0%, 30m change 31.557%, first touch TP, hypothetical exit TP 23.891% → WIN
