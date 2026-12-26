---
near_miss: "NM-2975"
symbol: "SOLC"
contract: "0x3beC20cEa41a5265c583cc481E7ad2FB9a79A68C"
detected_at: "2026-12-20T23:50:53-05:00"
failed_check: "F4"
failed_detail: "buys/sells 107/88=1.22 (need >=2)"
margin_diff: -0.784
margin_diff_pct: -39.2
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 12.146
max_drawdown_pct: 0.0
chg_30m_pct: 12.146
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 9.925
hypothetical_outcome: "WIN"
smart_wallet_count: 21
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2975 SOLC

Coin: [[SOLC-3beca68c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 107/88=1.22 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +224% (need +50..+300), 1h +224% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.25 (need >=0.82)
- [[Rule F3]] PASS: liq $40,824 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 107/88=1.22 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.68 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 12.146%, max drawdown 0.0%, 30m change 12.146%, first touch neither, hypothetical exit TIME_30M 9.925% → WIN
