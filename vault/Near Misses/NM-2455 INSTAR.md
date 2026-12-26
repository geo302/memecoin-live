---
near_miss: "NM-2455"
symbol: "INSTAR"
contract: "0xe6850f0006e92F7CE66C62aF8EdA3a36ba509023"
detected_at: "2026-12-19T20:03:19-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/55=1.22 (need >=2)"
margin_diff: -0.782
margin_diff_pct: -39.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 25.423
max_drawdown_pct: 0.0
chg_30m_pct: 25.423
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 22.939
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2455 INSTAR

Coin: [[INSTAR-e6859023]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/55=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +162% (need +50..+300), 1h +162% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $38,051 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/55=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.26 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 25.423%, max drawdown 0.0%, 30m change 25.423%, first touch TP, hypothetical exit TP 22.939% → WIN
