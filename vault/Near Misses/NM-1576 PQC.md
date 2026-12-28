---
near_miss: "NM-1576"
symbol: "PQC"
contract: "0x205f02C498727b7bDEF9ab6CcC22288f6628c5C6"
detected_at: "2026-12-17T19:46:40-05:00"
failed_check: "F4"
failed_detail: "buys/sells 88/82=1.07 (need >=2)"
margin_diff: -0.927
margin_diff_pct: -46.35
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 11.706
max_drawdown_pct: 0.0
chg_30m_pct: 11.706
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.494
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1576 PQC

Coin: [[PQC-205fc5c6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 88/82=1.07 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +195% (need +50..+300), 1h +195% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.11 (need >=0.82)
- [[Rule F3]] PASS: liq $37,436 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 88/82=1.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.25 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 11.706%, max drawdown 0.0%, 30m change 11.706%, first touch neither, hypothetical exit TIME_30M 9.494% → WIN
