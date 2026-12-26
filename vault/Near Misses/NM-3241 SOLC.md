---
near_miss: "NM-3241"
symbol: "SOLC"
contract: "0x4Cc8B22907084E0937e78dD086C84B969BAe8052"
detected_at: "2026-12-21T18:39:43-05:00"
failed_check: "F4"
failed_detail: "buys/sells 60/51=1.18 (need >=2)"
margin_diff: -0.824
margin_diff_pct: -41.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 51.272
max_drawdown_pct: 0.0
chg_30m_pct: 51.272
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 23.564
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3241 SOLC

Coin: [[SOLC-4cc88052]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 60/51=1.18 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +133% (need +50..+300), 1h +133% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $34,047 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 60/51=1.18 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.22 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 51.272%, max drawdown 0.0%, 30m change 51.272%, first touch TP, hypothetical exit TP 23.564% → WIN
