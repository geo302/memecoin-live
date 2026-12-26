---
near_miss: "NM-1662"
symbol: "NETWORK"
contract: "0xacd378a3c107B32640E4eE7AeAEa52ca3F436EE4"
detected_at: "2026-12-18T02:30:46-05:00"
failed_check: "F4"
failed_detail: "buys/sells 96/82=1.17 (need >=2)"
margin_diff: -0.829
margin_diff_pct: -41.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -1.74
chg_30m_pct: -1.74
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -3.686
hypothetical_outcome: "LOSS"
smart_wallet_count: 22
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-1662 NETWORK

Coin: [[NETWORK-acd36ee4]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 96/82=1.17 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +221% (need +50..+300), 1h +221% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.24 (need >=0.82)
- [[Rule F3]] PASS: liq $38,505 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 96/82=1.17 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.58 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -1.74%, 30m change -1.74%, first touch neither, hypothetical exit F6_TIME -3.686% → LOSS
