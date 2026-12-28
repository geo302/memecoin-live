---
near_miss: "NM-0502"
symbol: "MAKERS"
contract: "0x398831b7653eFc8022484D0A48C1B5ff50d6cF16"
detected_at: "2026-12-12T15:56:25-05:00"
failed_check: "F1"
failed_detail: "5m +517% (need +50..+300), 1h +517% (need <= +3500)"
margin_diff: 217.0
margin_diff_pct: 72.33
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 0.0
max_drawdown_pct: -8.155
chg_30m_pct: -2.215
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -4.151
hypothetical_outcome: "LOSS"
smart_wallet_count: 24
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0502 MAKERS

Coin: [[MAKERS-3988cf16]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +517% (need +50..+300), 1h +517% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +517% (need +50..+300), 1h +517% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.96 (need >=0.82)
- [[Rule F3]] PASS: liq $23,634 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 62/30=2.07 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.09 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 0.0%, max drawdown -8.155%, 30m change -2.215%, first touch neither, hypothetical exit F6_TIME -4.151% → LOSS
