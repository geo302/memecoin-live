---
near_miss: "NM-3945"
symbol: "Ollie"
contract: "0xB244a928E4ea0eC4cBaBda42069D8bd54977de4B"
detected_at: "2026-12-23T14:42:49-05:00"
failed_check: "F4"
failed_detail: "buys/sells 53/41=1.29 (need >=2)"
margin_diff: -0.707
margin_diff_pct: -35.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 64.571
max_drawdown_pct: 0.0
chg_30m_pct: 64.571
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 29.666
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3945 Ollie

Coin: [[Ollie-b244de4b]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 53/41=1.29 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +146% (need +50..+300), 1h +146% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.82 (need >=0.82)
- [[Rule F3]] PASS: liq $35,740 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 53/41=1.29 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.41 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 64.571%, max drawdown 0.0%, 30m change 64.571%, first touch TP, hypothetical exit TP 29.666% → WIN
