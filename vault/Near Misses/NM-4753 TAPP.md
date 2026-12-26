---
near_miss: "NM-4753"
symbol: "TAPP"
contract: "0x1c4CfBeA40c8F2c944E3Fe077AA6D338bcF3b9c3"
detected_at: "2026-12-25T15:03:23-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/61=1.31 (need >=2)"
margin_diff: -0.689
margin_diff_pct: -34.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 18.672
max_drawdown_pct: 0.0
chg_30m_pct: 18.672
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 16.322
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4753 TAPP

Coin: [[TAPP-1c4cb9c3]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/61=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +253% (need +50..+300), 1h +253% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $44,569 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/61=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.56 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 18.672%, max drawdown 0.0%, 30m change 18.672%, first touch neither, hypothetical exit TIME_30M 16.322% → WIN
