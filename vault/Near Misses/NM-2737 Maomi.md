---
near_miss: "NM-2737"
symbol: "Maomi"
contract: "0x858cA402761DA77F4713253972E0e30B57A38C95"
detected_at: "2026-12-20T10:55:16-05:00"
failed_check: "F4"
failed_detail: "buys/sells 102/104=0.98 (need >=2)"
margin_diff: -1.019
margin_diff_pct: -50.95
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.754
max_drawdown_pct: 0.0
chg_30m_pct: 3.754
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 1.699
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2737 Maomi

Coin: [[Maomi-858c8c95]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 102/104=0.98 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +210% (need +50..+300), 1h +210% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.14 (need >=0.82)
- [[Rule F3]] PASS: liq $40,584 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 102/104=0.98 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.1 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.754%, max drawdown 0.0%, 30m change 3.754%, first touch neither, hypothetical exit F6_TIME 1.699% → WIN
