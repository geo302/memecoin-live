---
near_miss: "NM-0513"
symbol: "CONCENTRIC"
contract: "0xa883D57A656a7EbaE9d18BD6552c9F09BFeA6CA6"
detected_at: "2026-12-12T17:53:33-05:00"
failed_check: "F1"
failed_detail: "5m +511% (need +50..+300), 1h +511% (need <= +3500)"
margin_diff: 211.0
margin_diff_pct: 70.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 6.815
max_drawdown_pct: -3.127
chg_30m_pct: -3.127
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -5.046
hypothetical_outcome: "LOSS"
smart_wallet_count: 23
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0513 CONCENTRIC

Coin: [[CONCENTRIC-a8836ca6]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +511% (need +50..+300), 1h +511% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +511% (need +50..+300), 1h +511% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.93 (need >=0.82)
- [[Rule F3]] PASS: liq $23,590 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 60/29=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.07 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 6.815%, max drawdown -3.127%, 30m change -3.127%, first touch neither, hypothetical exit F6_TIME -5.046% → LOSS
