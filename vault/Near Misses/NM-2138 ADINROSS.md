---
near_miss: "NM-2138"
symbol: "ADINROSS"
contract: "0xe526837D0Fc29CFc39B6d4169BA75EC4a5cB160a"
detected_at: "2026-12-19T04:25:41-05:00"
failed_check: "F4"
failed_detail: "buys/sells 121/71=1.70 (need >=2)"
margin_diff: -0.296
margin_diff_pct: -14.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 35.52
max_drawdown_pct: 0.0
chg_30m_pct: 35.52
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 32.837
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2138 ADINROSS

Coin: [[ADINROSS-e526160a]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 121/71=1.70 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +268% (need +50..+300), 1h +703% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.82 (need >=0.82)
- [[Rule F3]] PASS: liq $28,813 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 121/71=1.70 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.23 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 35.52%, max drawdown 0.0%, 30m change 35.52%, first touch TP, hypothetical exit TP 32.837% → WIN
