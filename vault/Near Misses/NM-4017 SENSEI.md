---
near_miss: "NM-4017"
symbol: "SENSEI"
contract: "0x47a00Eb69cfFdc1e814524dc7d9b30bb7be71c16"
detected_at: "2026-12-23T19:16:35-05:00"
failed_check: "F4"
failed_detail: "buys/sells 122/94=1.30 (need >=2)"
margin_diff: -0.702
margin_diff_pct: -35.1
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: 0.0
chg_30m_pct: 0.0
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.98
hypothetical_outcome: "LOSS"
smart_wallet_count: 28
tags: ["near-miss", "failed/F4", "loss"]
---
# Near miss NM-4017 SENSEI

Coin: [[SENSEI-47a01c16]]  ·  Failed only: [[Rule F4]]  ·  [[Near Misses]]

Never traded. Failed **F4**: buys/sells 122/94=1.30 (need >=2)

## All checks
- [[Rule F1]] PASS: 5m +90.75% (need +50..+300), 1h +595% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 2.59 (need >=0.82)
- [[Rule F3]] PASS: liq $26,529 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] FAIL: buys/sells 122/94=1.30 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.19 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown 0.0%, 30m change 0.0%, first touch neither, hypothetical exit F6_TIME -1.98% → LOSS
