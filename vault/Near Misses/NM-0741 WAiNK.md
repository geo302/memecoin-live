---
near_miss: "NM-0741"
symbol: "WAiNK"
contract: "0xeCe8786f1b7269Ef4396A76BacbD3965c7A22D90"
detected_at: "2026-12-15T06:33:52-05:00"
failed_check: "F4"
failed_detail: "buys/sells 86/68=1.26 (need >=2)"
margin_diff: -0.735
margin_diff_pct: -36.75
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 14.602
max_drawdown_pct: 0.0
chg_30m_pct: 10.693
tp_before_sl: false
hypothetical_exit: "TIME_30M"
hypothetical_pnl_pct: 8.501
hypothetical_outcome: "WIN"
smart_wallet_count: 10
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0741 WAiNK

Coin: [[WAiNK-ece82d90]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 86/68=1.26 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +161% (need +50..+300), 1h +161% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $33,620 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 86/68=1.26 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.45 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 14.602%, max drawdown 0.0%, 30m change 10.693%, first touch neither, hypothetical exit TIME_30M 8.501% → WIN
