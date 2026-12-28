---
near_miss: "NM-2515"
symbol: "INSTAR"
contract: "0xff55d5e306EdDf00f135d9DB9BD17f47547B0030"
detected_at: "2026-12-19T23:05:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 71/68=1.04 (need >=2)"
margin_diff: -0.956
margin_diff_pct: -47.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 50.342
max_drawdown_pct: 0.0
chg_30m_pct: 50.342
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 47.365
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2515 INSTAR

Coin: [[INSTAR-ff550030]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 71/68=1.04 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +126% (need +50..+300), 1h +126% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $34,982 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 71/68=1.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.04 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 50.342%, max drawdown 0.0%, 30m change 50.342%, first touch TP, hypothetical exit TP 47.365% → WIN
