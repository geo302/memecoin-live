---
near_miss: "NM-1167"
symbol: "Kirk"
contract: "0xC66facbA82a3e2E46c57aE6488cea94d26D7919c"
detected_at: "2026-12-16T17:30:30-05:00"
failed_check: "F4"
failed_detail: "buys/sells 67/62=1.08 (need >=2)"
margin_diff: -0.919
margin_diff_pct: -45.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 36.445
max_drawdown_pct: 0.0
chg_30m_pct: 23.301
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 33.743
hypothetical_outcome: "WIN"
smart_wallet_count: 13
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1167 Kirk

Coin: [[Kirk-c66f919c]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 67/62=1.08 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +164% (need +50..+300), 1h +164% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.92 (need >=0.82)
- [[Rule F3]] PASS: liq $33,004 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 67/62=1.08 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.08 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 36.445%, max drawdown 0.0%, 30m change 23.301%, first touch TP, hypothetical exit TP 33.743% → WIN
