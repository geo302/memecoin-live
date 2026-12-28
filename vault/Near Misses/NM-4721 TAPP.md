---
near_miss: "NM-4721"
symbol: "TAPP"
contract: "0x2c55CcaE77b3DF6813D21737aE23c9fD12546313"
detected_at: "2026-12-25T12:10:51-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/84=1.05 (need >=2)"
margin_diff: -0.952
margin_diff_pct: -47.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 17.982
max_drawdown_pct: 0.0
chg_30m_pct: 17.982
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 15.646
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4721 TAPP

Coin: [[TAPP-2c556313]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/84=1.05 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +238% (need +50..+300), 1h +238% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.07 (need >=0.82)
- [[Rule F3]] PASS: liq $43,571 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/84=1.05 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.17 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 17.982%, max drawdown 0.0%, 30m change 17.982%, first touch neither, hypothetical exit TIME_30M 15.646% → WIN
