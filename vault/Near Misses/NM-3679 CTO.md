---
near_miss: "NM-3679"
symbol: "CTO"
contract: "0xf3C2Bdb4EBA5718b466857359210598955E06a18"
detected_at: "2026-12-22T21:44:01-05:00"
failed_check: "F4"
failed_detail: "buys/sells 82/69=1.19 (need >=2)"
margin_diff: -0.812
margin_diff_pct: -40.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 41.081
max_drawdown_pct: 0.0
chg_30m_pct: 41.081
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 38.287
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3679 CTO

Coin: [[CTO-f3c26a18]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 82/69=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +170% (need +50..+300), 1h +170% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.12 (need >=0.82)
- [[Rule F3]] PASS: liq $37,399 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 82/69=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.5 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 41.081%, max drawdown 0.0%, 30m change 41.081%, first touch TP, hypothetical exit TP 38.287% → WIN
