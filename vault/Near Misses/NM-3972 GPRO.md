---
near_miss: "NM-3972"
symbol: "GPRO"
contract: "0xF683a70f95ec66b2B17C1F7aA11Dbed467EcC0E6"
detected_at: "2026-12-23T16:16:59-05:00"
failed_check: "F4"
failed_detail: "buys/sells 81/67=1.21 (need >=2)"
margin_diff: -0.791
margin_diff_pct: -39.55
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.319
max_drawdown_pct: 0.0
chg_30m_pct: 2.208
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.184
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3972 GPRO

Coin: [[GPRO-f683c0e6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 81/67=1.21 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +251% (need +50..+300), 1h +251% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.95 (need >=0.82)
- [[Rule F3]] PASS: liq $42,639 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 81/67=1.21 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.37 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.319%, max drawdown 0.0%, 30m change 2.208%, first touch neither, hypothetical exit F6_TIME 0.184% → WIN
