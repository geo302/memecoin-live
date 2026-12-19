---
near_miss: "NM-1222"
symbol: "Pablo"
contract: "0x9dE0773d9a4fcc85B09083563F420467472b7A37"
detected_at: "2026-12-16T21:43:38-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/71=1.14 (need >=2)"
margin_diff: -0.859
margin_diff_pct: -42.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 22.329
max_drawdown_pct: 0.0
chg_30m_pct: 22.329
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.906
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1222 Pablo

Coin: [[Pablo-9de07a37]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/71=1.14 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +159% (need +50..+300), 1h +159% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $33,712 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/71=1.14 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.24 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 22.329%, max drawdown 0.0%, 30m change 22.329%, first touch TP, hypothetical exit TP 19.906% → WIN
