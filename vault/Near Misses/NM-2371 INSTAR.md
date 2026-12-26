---
near_miss: "NM-2371"
symbol: "INSTAR"
contract: "0x842C5DD6c74FC1Ca15C27294528911726A790535"
detected_at: "2026-12-19T15:41:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 73/62=1.18 (need >=2)"
margin_diff: -0.823
margin_diff_pct: -41.15
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.893
max_drawdown_pct: 0.0
chg_30m_pct: 39.893
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.123
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2371 INSTAR

Coin: [[INSTAR-842c0535]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 73/62=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +158% (need +50..+300), 1h +158% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.01 (need >=0.82)
- [[Rule F3]] PASS: liq $37,376 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 73/62=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 39.893%, max drawdown 0.0%, 30m change 39.893%, first touch TP, hypothetical exit TP 37.123% → WIN
