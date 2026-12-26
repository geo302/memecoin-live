---
near_miss: "NM-3333"
symbol: "Loom"
contract: "0x8E5a3a87Dc9f9f982D5c6D211fb054817eA3A1c9"
detected_at: "2026-12-22T00:17:11-05:00"
failed_check: "F4"
failed_detail: "buys/sells 103/79=1.30 (need >=2)"
margin_diff: -0.696
margin_diff_pct: -34.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 4.552
max_drawdown_pct: 0.0
chg_30m_pct: 4.068
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 2.007
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3333 Loom

Coin: [[Loom-8e5aa1c9]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 103/79=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +268% (need +50..+300), 1h +268% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.15 (need >=0.82)
- [[Rule F3]] PASS: liq $43,039 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 103/79=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.76 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 4.552%, max drawdown 0.0%, 30m change 4.068%, first touch neither, hypothetical exit F6_TIME 2.007% → WIN
