---
near_miss: "NM-0117"
symbol: "PUFFOO"
contract: "0x389BB51Aaef529a000b47F6C8AD73F8e6526aF8F"
detected_at: "2026-12-03T20:26:24-05:00"
failed_check: "F4"
failed_detail: "buys/sells 1322/1037=1.27 (need >=2)"
margin_diff: -0.725
margin_diff_pct: -36.25
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 113.661
max_drawdown_pct: -3.438
chg_30m_pct: 95.938
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 19.855
hypothetical_outcome: "WIN"
smart_wallet_count: 0
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-0117 PUFFOO

Coin: [[PUFFOO-389baf8f]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 1322/1037=1.27 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +75.11% (need +50..+150)
- [[Rule F2]] PASS: vol1h/liq 15.25 (need >=0.82)
- [[Rule F3]] PASS: liq $36,390 (need >=$30,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 1322/1037=1.27 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [tax 0.0/0.0%, top10 6.9%, LP locked 100% (info only, not a gate), hp no]

## 30-minute tracking
status done, max gain 113.661%, max drawdown -3.438%, 30m change 95.938%, first touch TP, hypothetical exit TP 19.855% → WIN
