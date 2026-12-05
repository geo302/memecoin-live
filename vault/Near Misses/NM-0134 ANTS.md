---
near_miss: "NM-0134"
symbol: "ANTS"
contract: "0x25157582E96bc70344B92c402e29f5196e1C47d9"
detected_at: "2026-12-04T13:35:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 1684/1797=0.94 (need >=2)"
margin_diff: -1.063
margin_diff_pct: -53.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 230.314
max_drawdown_pct: 0.0
chg_30m_pct: 230.314
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 31.112
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0134 ANTS

Coin: [[ANTS-251547d9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 1684/1797=0.94 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +54.54% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 14.15 (need >=0.82)
- [[Rule F3]] PASS: liq $51,393 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 1684/1797=0.94 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.87 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, LP locked 0% (info only, not a gate), hp no; not reported (non-blocking): holders]

## 30-minute tracking
status done, max gain 230.314%, max drawdown 0.0%, 30m change 230.314%, first touch TP, hypothetical exit TP 31.112% → WIN
