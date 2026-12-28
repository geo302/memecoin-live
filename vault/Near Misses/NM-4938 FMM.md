---
near_miss: "NM-4938"
symbol: "FMM"
contract: "0xf31627E9c9673b5B71380c94FB8e9e38DA0d7871"
detected_at: "2026-12-26T00:49:22-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/48=1.40 (need >=2)"
margin_diff: -0.604
margin_diff_pct: -30.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 65.209
max_drawdown_pct: 0.0
chg_30m_pct: 65.209
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 51.804
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4938 FMM

Coin: [[FMM-f3167871]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/48=1.40 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +158% (need +50..+300), 1h +158% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.86 (need >=0.82)
- [[Rule F3]] PASS: liq $37,639 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/48=1.40 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.65 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 65.209%, max drawdown 0.0%, 30m change 65.209%, first touch TP, hypothetical exit TP 51.804% → WIN
