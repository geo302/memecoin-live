---
near_miss: "NM-0136"
symbol: "ANTS"
contract: "0x25157582E96bc70344B92c402e29f5196e1C47d9"
detected_at: "2026-12-04T14:43:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 1472/1887=0.78 (need >=2)"
margin_diff: -1.22
margin_diff_pct: -61.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 57.322
max_drawdown_pct: -27.476
chg_30m_pct: -27.476
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 28.574
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0136 ANTS

Coin: [[ANTS-251547d9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 1472/1887=0.78 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +63.66% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 9.12 (need >=0.82)
- [[Rule F3]] PASS: liq $92,787 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 1472/1887=0.78 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.56 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, top10 2.8%, LP locked 0% (info only, not a gate), hp no]

## 30-minute tracking
status done, max gain 57.322%, max drawdown -27.476%, 30m change -27.476%, first touch TP, hypothetical exit TP 28.574% → WIN
