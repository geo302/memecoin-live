---
near_miss: "NM-2871"
symbol: "ETHCH"
contract: "0x8c0107A9251e6A0B4CeD0eAc5e8f5e76dA487b30"
detected_at: "2026-12-20T17:00:26-05:00"
failed_check: "F4"
failed_detail: "buys/sells 93/83=1.12 (need >=2)"
margin_diff: -0.88
margin_diff_pct: -44.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 8.605
max_drawdown_pct: 0.0
chg_30m_pct: 8.605
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 6.454
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2871 ETHCH

Coin: [[ETHCH-8c017b30]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 93/83=1.12 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +256% (need +50..+300), 1h +256% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $43,621 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 93/83=1.12 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.16 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 8.605%, max drawdown 0.0%, 30m change 8.605%, first touch neither, hypothetical exit F6_TIME 6.454% → WIN
