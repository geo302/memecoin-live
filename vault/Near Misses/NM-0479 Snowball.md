---
near_miss: "NM-0479"
symbol: "Snowball"
contract: "0xE6A473874389bE9e8ca6521078FD82173791dC51"
detected_at: "2026-12-12T13:02:47-05:00"
failed_check: "F1"
failed_detail: "5m +441% (need +50..+300), 1h +441% (need <= +3500)"
margin_diff: 141.0
margin_diff_pct: 47.0
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.066
max_drawdown_pct: 0.0
chg_30m_pct: 15.018
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 12.74
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F1", "win"]
---
# Near miss NM-0479 Snowball

Coin: [[Snowball-e6a4dc51]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +441% (need +50..+300), 1h +441% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +441% (need +50..+300), 1h +441% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $22,126 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 55/27=2.04 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.03 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.066%, max drawdown 0.0%, 30m change 15.018%, first touch neither, hypothetical exit TIME_30M 12.74% → WIN
