---
near_miss: "NM-1330"
symbol: "PQC"
contract: "0x9ED1e1dBd7410684218800DBCaF96f07b2eD1FA7"
detected_at: "2026-12-17T05:23:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 83/66=1.26 (need >=2)"
margin_diff: -0.742
margin_diff_pct: -37.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -8.333
chg_30m_pct: -5.339
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -7.213
hypothetical_outcome: "LOSS"
smart_wallet_count: 33
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1330 PQC

Coin: [[PQC-9ed11fa7]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 83/66=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +189% (need +50..+300), 1h +189% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $36,147 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 83/66=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.44 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -8.333%, 30m change -5.339%, first touch neither, hypothetical exit F6_TIME -7.213% → LOSS
