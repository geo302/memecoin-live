---
near_miss: "NM-1345"
symbol: "Binu"
contract: "0xB28519302cCdDC5824FEAf663FC9b8DBa3603b62"
detected_at: "2026-12-17T06:09:58-05:00"
failed_check: "F4"
failed_detail: "buys/sells 65/54=1.20 (need >=2)"
margin_diff: -0.796
margin_diff_pct: -39.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 39.971
max_drawdown_pct: 0.0
chg_30m_pct: 29.083
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 37.2
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1345 Binu

Coin: [[Binu-b2853b62]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 65/54=1.20 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +159% (need +50..+300), 1h +159% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $34,697 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 65/54=1.20 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 39.971%, max drawdown 0.0%, 30m change 29.083%, first touch TP, hypothetical exit TP 37.2% → WIN
