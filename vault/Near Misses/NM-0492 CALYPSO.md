---
near_miss: "NM-0492"
symbol: "CALYPSO"
contract: "0xE0F8E4662989149aAeaAe53B7C1C6D590ca7bcFA"
detected_at: "2026-12-12T14:47:02-05:00"
failed_check: "F1"
failed_detail: "5m +488% (need +50..+300), 1h +488% (need <= +3500)"
margin_diff: 188.0
margin_diff_pct: 62.67
f7_status: "PASS"
tracking_status: "done"
max_gain_pct: 5.802
max_drawdown_pct: 0.0
chg_30m_pct: 0.066
tp_before_sl: false
hypothetical_exit: "F6_TIME"
hypothetical_pnl_pct: -1.915
hypothetical_outcome: "LOSS"
smart_wallet_count: 26
tags: ["near-miss", "failed/F1", "loss"]
---
# Near miss NM-0492 CALYPSO

Coin: [[CALYPSO-e0f8bcfa]]  ·  Failed only: [[Rule F1]]  ·  [[Near Misses]]

Never traded. Failed **F1**: 5m +488% (need +50..+300), 1h +488% (need <= +3500)

## All checks
- [[Rule F1]] FAIL: 5m +488% (need +50..+300), 1h +488% (need <= +3500)
- [[Rule F2]] PASS: vol1h/liq 0.84 (need >=0.82)
- [[Rule F3]] PASS: liq $23,046 (need >=$20,000; filter (c) >=$20,000 ok)
- [[Rule F4]] PASS: buys/sells 59/28=2.11 (need >=2)
- [[Rule F5]] PASS: fresh (no TP on ticker/address <6h)
- [[Rule b]] PASS: score 14.05 (need >=12)
- [[Rule WP]] PASS: winner_pattern ok
- [[Rule F7]] PASS: F7 PASS contract safety ok, sell confirmed by GoPlus [hp no; not reported (non-blocking): GoPlus taxes, holders]

## 30-minute tracking
status done, max gain 5.802%, max drawdown 0.0%, 30m change 0.066%, first touch neither, hypothetical exit F6_TIME -1.915% → LOSS
