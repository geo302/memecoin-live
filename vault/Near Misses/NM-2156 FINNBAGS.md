---
near_miss: "NM-2156"
symbol: "FINNBAGS"
contract: "0x05eE9e728c23CdFfa7959861b35B9a99fc822b3D"
detected_at: "2026-12-19T05:13:48-05:00"
failed_check: "F4"
failed_detail: "buys/sells 76/64=1.19 (need >=2)"
margin_diff: -0.812
margin_diff_pct: -40.6
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 62.468
max_drawdown_pct: 0.0
chg_30m_pct: 62.468
tp_before_sl: true
hypothetical_exit: "TP"
hypothetical_pnl_pct: 59.251
hypothetical_outcome: "WIN"
smart_wallet_count: null
tags: ["near-miss", "failed/F4", "win"]
---
# Near miss NM-2156 FINNBAGS

Coin: [[FINNBAGS-05ee2b3d]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 76/64=1.19 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +167% (need +50..+300), 1h +167% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.94 (need >=0.82)
- [[Rule F3]] PASS: liq $38,506 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 76/64=1.19 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 12.31 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 62.468%, max drawdown 0.0%, 30m change 62.468%, first touch TP, hypothetical exit TP 59.251% → WIN
