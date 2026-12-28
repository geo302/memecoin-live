---
near_miss: "NM-1126"
symbol: "CLICKING"
contract: "0x296e6d025c4D7143db17DE90ef68ad96abc84941"
detected_at: "2026-12-16T14:10:55-05:00"
failed_check: "F4"
failed_detail: "buys/sells 80/84=0.95 (need >=2)"
margin_diff: -1.048
margin_diff_pct: -52.4
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 3.628
max_drawdown_pct: 0.0
chg_30m_pct: 2.646
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: 0.613
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-1126 CLICKING

Coin: [[CLICKING-296e4941]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 80/84=0.95 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +162% (need +50..+300), 1h +162% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 1.09 (need >=0.82)
- [[Rule F3]] PASS: liq $32,731 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 80/84=0.95 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.0 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 3.628%, max drawdown 0.0%, 30m change 2.646%, first touch neither, hypothetical exit F6_TIME 0.613% → WIN
