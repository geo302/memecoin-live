---
near_miss: "NM-0331"
symbol: "CHIPS"
contract: "0xd7E145ABC3495f51450a7D5e11443d072646B777"
detected_at: "2026-12-09T10:56:06-05:00"
failed_check: "F2"
failed_detail: "vol1h/liq 0.62 (need >=0.82)"
margin_diff: -0.203
margin_diff_pct: -24.76
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 10.571
max_drawdown_pct: 0.0
chg_30m_pct: 10.571
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 8.382
hypothetical_outcome: "WIN"
smart_wallet_count: 47
tags: ["near-miss", "failed/F2", "win"]
---
# Near miss NM-0331 CHIPS

Coin: [[CHIPS-d7e1b777]]  ·  Failed only: [[Rule F2]]  ·  [[Near Misses]]

Never traded. Failed **F2**: vol1h/liq 0.62 (need >=0.82)

## All checks
- [[Rule F1]] PASS: 5m +177% (need +50..+300), 1h +243% (need <= +3500)
- [[Rule F2]] FAIL: vol1h/liq 0.62 (need >=0.82)
- [[Rule F3]] PASS: liq $22,696 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 89/42=2.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 13.86 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 10.571%, max drawdown 0.0%, 30m change 10.571%, first touch neither, hypothetical exit F6_TIME 8.382% → WIN
