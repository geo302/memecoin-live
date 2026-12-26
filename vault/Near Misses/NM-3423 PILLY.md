---
near_miss: "NM-3423"
symbol: "PILLY"
contract: "0xEee63c2d8670a01513D3E0501e18DDB65F0b9b60"
detected_at: "2026-12-22T05:23:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/53=1.26 (need >=2)"
margin_diff: -0.736
margin_diff_pct: -36.8
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 41.569
max_drawdown_pct: 0.0
chg_30m_pct: 41.569
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 35.306
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-3423 PILLY

Coin: [[PILLY-eee69b60]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/53=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +131% (need +50..+300), 1h +131% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.87 (need >=0.82)
- [[Rule F3]] PASS: liq $33,554 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/53=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.4 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 41.569%, max drawdown 0.0%, 30m change 41.569%, first touch TP, hypothetical exit TP 35.306% → WIN
