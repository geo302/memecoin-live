---
near_miss: "NM-1637"
symbol: "NETWORK"
contract: "0x0C7D4D87467Ce12c6C88bfE563Ac195D7f2ffD4E"
detected_at: "2026-12-18T00:41:06-05:00"
failed_check: "F4"
failed_detail: "buys/sells 102/96=1.06 (need >=2)"
margin_diff: -0.938
margin_diff_pct: -46.9
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -6.159
chg_30m_pct: -1.2
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.157
hypothetical_outcome: "LOSS"
smart_wallet_count: 22
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1637 NETWORK

Coin: [[NETWORK-0c7dfd4e]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 102/96=1.06 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +256% (need +50..+300), 1h +256% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.15 (need >=0.82)
- [[Rule F3]] PASS: liq $40,651 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 102/96=1.06 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.27 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -6.159%, 30m change -1.2%, first touch neither, hypothetical exit F6_TIME -3.157% → LOSS
