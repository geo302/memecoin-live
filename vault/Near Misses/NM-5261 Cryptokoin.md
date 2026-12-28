---
near_miss: "NM-5261"
symbol: "Cryptokoin"
contract: "0x60E4627C6d3465b75a1f7722Da9e88A9B8c51d28"
detected_at: "2026-12-26T19:06:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 184/106=1.74 (need >=2)"
margin_diff: -0.264
margin_diff_pct: -13.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-5261 Cryptokoin

Coin: [[Cryptokoin-60e41d28]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 184/106=1.74 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +87.4% (need +50..+300), 1h +547% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.72 (need >=0.82)
- [[Rule F3]] PASS: liq $26,093 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 184/106=1.74 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 15.2 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
