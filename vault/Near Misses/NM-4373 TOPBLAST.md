---
near_miss: "NM-4373"
symbol: "TOPBLAST"
contract: "0x53CE19394e4Ffe980A540319CA3D384A1fdDC9a6"
detected_at: "2026-12-24T15:32:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 59/45=1.31 (need >=2)"
margin_diff: -0.689
margin_diff_pct: -34.45
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 42.996
max_drawdown_pct: 0.0
chg_30m_pct: 42.996
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 39.275
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-4373 TOPBLAST

Coin: [[TOPBLAST-53cec9a6]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 59/45=1.31 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +167% (need +50..+300), 1h +167% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $37,773 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 59/45=1.31 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.55 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 42.996%, max drawdown 0.0%, 30m change 42.996%, first touch TP, hypothetical exit TP 39.275% → WIN
